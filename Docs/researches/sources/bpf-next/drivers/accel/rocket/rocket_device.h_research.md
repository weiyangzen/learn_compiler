# Research: sources/bpf-next/drivers/accel/rocket/rocket_device.h

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/rocket/rocket_device.h`
- Purpose: public Rocket device container definition.
- Important symbols/configuration: `struct rocket_device` with embedded `drm_device`, scheduler mutex, dynamic `cores[]`, and `to_rocket_device()` helper.
- Integration role: common type passed across probe, file-private, GEM, and scheduler code.
- Study notes: very small header; the global facade design is visible here.
