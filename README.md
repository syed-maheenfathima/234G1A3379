# Vehicle Maintenance Optimization API

A REST API built with Express.js and MongoDB to manage vehicle maintenance scheduling with operational impact optimization.

## Features

✅ **Full CRUD Operations** - Create, read, update, and delete vehicles
✅ **Knapsack Optimization** - Maximize operational impact within mechanic hour budget
✅ **Real-time Statistics** - Get aggregated maintenance metrics
✅ **MongoDB Integration** - Persistent data storage
✅ **Postman Ready** - Pre-built collection for API testing

## Quick Start

### Prerequisites
- Node.js (v14+)
- MongoDB (local or Atlas)

### Installation

1. **Install Dependencies**
```bash
npm install
```

2. **Configure MongoDB** (`.env` file)
```
MONGODB_URI=mongodb://localhost:27017/vehicle-maintenance
PORT=3000
```

3. **Start Server**
```bash
npm start
```

Server runs on: `http://localhost:3000`

## API Endpoints Summary

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/health` | Health check |
| POST | `/api/vehicles` | Create vehicle |
| GET | `/api/vehicles` | Get all vehicles |
| GET | `/api/vehicles/:vehicleId` | Get single vehicle |
| PUT | `/api/vehicles/:vehicleId` | Update vehicle |
| DELETE | `/api/vehicles/:vehicleId` | Delete vehicle |
| POST | `/api/maintenance/optimize` | Calculate optimal schedule |
| GET | `/api/maintenance/statistics` | Get statistics |

## Postman Integration

1. Open Postman
2. Click **Import** → **File**
3. Select `POSTMAN_COLLECTION.json`
4. All endpoints ready to test!

## Vehicle Schema

```json
{
  "vehicleId": "VEH001",
  "name": "Truck A",
  "operationalImpactScore": 85,
  "estimatedServiceDuration": 4.5,
  "status": "pending"
}
```

**Fields:**
- `vehicleId`: Unique identifier (string)
- `name`: Vehicle name (string)
- `operationalImpactScore`: 0-100 severity rating
- `estimatedServiceDuration`: Hours needed for service
- `status`: pending | in-service | active

## Optimization Algorithm

The `/api/maintenance/optimize` endpoint uses **0/1 Knapsack Algorithm**:

**Problem:** Select vehicles to service that maximize operational impact score within daily mechanic hour budget

**Input:**
```json
{
  "dailyBudgetHours": 10
}
```

**Output:**
```json
{
  "schedule": [...],
  "summary": {
    "vehiclesSelected": 2,
    "totalImpactScore": 155,
    "totalDuration": 7.7,
    "remainingBudget": 2.3,
    "utilizationPercentage": 77.0
  }
}
```

## Example Usage

### Create Vehicles
```bash
curl -X POST http://localhost:3000/api/vehicles \
  -H "Content-Type: application/json" \
  -d '{
    "vehicleId": "VEH001",
    "name": "Truck A",
    "operationalImpactScore": 85,
    "estimatedServiceDuration": 4.5
  }'
```

### Get Optimal Schedule
```bash
curl -X POST http://localhost:3000/api/maintenance/optimize \
  -H "Content-Type: application/json" \
  -d '{"dailyBudgetHours": 10}'
```

### Get Statistics
```bash
curl -X GET http://localhost:3000/api/maintenance/statistics
```

## File Structure

```
.
├── config/
│   └── server.js           # Main Express server & routes
├── .env                    # Environment variables
├── package.json            # Dependencies
├── API_DOCUMENTATION.md    # Full API reference
├── POSTMAN_COLLECTION.json # Postman collection
└── README.md              # This file
```

## Documentation

- **Full API Docs:** See [API_DOCUMENTATION.md](API_DOCUMENTATION.md)
- **Sample Requests:** Check [POSTMAN_COLLECTION.json](POSTMAN_COLLECTION.json)

## Error Handling

All endpoints return proper HTTP status codes:
- `200` - Success (GET, PUT, DELETE)
- `201` - Created (POST)
- `400` - Bad Request
- `404` - Not Found
- `500` - Server Error

## Support

For issues or questions:
1. Check [API_DOCUMENTATION.md](API_DOCUMENTATION.md) for endpoint details
2. Review examples in [POSTMAN_COLLECTION.json](POSTMAN_COLLECTION.json)
3. Verify MongoDB connection in `.env`

---

**Built with:** Express.js, MongoDB, Mongoose
