# Research: sources/bpf-next/drivers/thermal/thermal_of.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_of.c`
- Purpose: device-tree parser and registrar for thermal zones described in `thermal-zones`.
- Important symbols: `thermal_of_get_trip_type()`, `thermal_of_populate_trip()`, `thermal_of_trips_init()`, `of_thermal_zone_find()`, `thermal_of_parameters_init()`, `thermal_of_should_bind()`, `thermal_of_zone_register()`, `devm_thermal_of_zone_register()`.
- Dependencies: OF APIs, thermal core, DT conventions such as `trips`, `thermal-sensors`, `cooling-maps`, `polling-delay`, `coefficients`, `critical-action`.
- Integration role: given a sensor node and sensor ID, it locates the owning thermal zone, parses trip points and zone parameters, installs OF-specific `should_bind` logic for cooling maps, registers the thermal zone, then enables it.
- Risks: correctness depends on DT schema discipline, but this file largely validates only presence/basic shape; parsed trip temperatures/hysteresis become live mutable thermal-trip objects. `critical-action` only affects zones whose ops did not already provide `.critical`.
- Study notes: this is the main bridge from firmware description into `thermal_zone_device_register_with_trips()`.
