# TSI VRP – Vehicle Routing Lab

A simple phone-friendly web app for teaching the Vehicle Routing Problem (VRP) in "ICT for Transport and Logistics".

- **1 Setup:** student name, unit, number of vehicles, capacity per vehicle
- **2 Locations:** search a place, tap the map, use current location, or paste Google Maps coordinates. One warehouse.
- **Find best route:** Clarke-Wright savings + 2-opt + relocate, on real road distances (OSRM, OpenStreetMap data)
- **3 Result:** routes on the map, total road km, comparison with Clarke-Wright, note to teacher, share link

Map tiles: Esri. Road routing: public OSRM demo server. Place search: Photon (OpenStreetMap).
