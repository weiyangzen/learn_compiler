# Research: sources/bpf-next/drivers/input/misc/adxl34x.h

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/adxl34x.h`
- Purpose: shared header for ADXL34x transport drivers.
- Important symbols: `struct adxl34x_bus_ops`, `adxl34x_probe()`, exported PM ops and sysfs group list.
- Dependencies: common core plus transport-specific bus drivers.
- Integration role: minimal contract between bus wrappers and core logic.
- Risks: none visible beyond the expected requirement that bus ops faithfully implement byte and block access.
- Study notes: all transport-specific behavior is collapsed into three callbacks and a `bustype`.
