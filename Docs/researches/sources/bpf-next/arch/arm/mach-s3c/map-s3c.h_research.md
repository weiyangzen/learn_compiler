# Research: sources/bpf-next/arch/arm/mach-s3c/map-s3c.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/map-s3c.h`
- Purpose: S3C64XX/S5P extension of base VA layout; defines CPU-specific virtual regions for GPIO, modem, and USB HS PHY.
- Dependencies/integration: includes `map.h` and `map-s5p.h`, so it sits in the middle of the map-header stack. Study note: comments highlight the need to preserve physical/virtual offsets for early 1:1 assumptions.
