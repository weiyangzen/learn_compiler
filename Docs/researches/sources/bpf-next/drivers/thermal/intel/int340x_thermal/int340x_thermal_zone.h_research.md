# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/int340x_thermal_zone.h

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/int340x_thermal_zone.h`
- Purpose: shared declarations for the INT340x zone helper and the zone-private structure.
- Key symbols/config: `INT340X_THERMAL_MAX_ACT_TRIP_COUNT`, `INT340X_THERMAL_MAX_TRIP_COUNT`, `struct int34x_thermal_zone`, helper accessors/update wrapper.
- Dependencies/integration: includes LPAT conversion support and thermal framework types.
- Risks/study notes: `priv_data` is an opaque attachment hook for callers; the header is the stable seam used by multiple participant drivers.
