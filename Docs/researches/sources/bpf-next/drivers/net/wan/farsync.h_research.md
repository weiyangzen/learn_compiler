# Research: sources/bpf-next/drivers/net/wan/farsync.h

Source group: `group-002717-e87ea6daf982`
Grouped report: `Docs/researches/groups/group-002717-e87ea6daf982_research.md`

## `sources/bpf-next/drivers/net/wan/farsync.h`
- Purpose: user-visible ABI and shared constants for the FarSync driver: ioctl numbers, config/status structure, card/port types, clocking/protocol enums, and debug bit definitions.
- Important symbols/config: `FSTWRITE`, `FSTCPURESET`, `FSTCPURELEASE`, `FSTGETCONF`, `FSTSETCONF`; `struct fstioc_write`; `struct fstioc_info`; validity mask bits `FSTVAL_*`; card types `FST_TYPE_*`; states `FST_*`; interface/protocol/clock/V.24/TE1 configuration enums.
- Dependencies: consumed by `farsync.c` and by user space issuing private ioctls; several values are explicitly coupled to firmware/shared-memory semantics.
- Integration role: this is the stable control/status contract between applications and the driver, especially for firmware download and TE1/X.21/V.35/V.24 configuration reporting.
- Risks: many constants are dual-use with firmware, so changing numeric values would be ABI and firmware compatibility breakage. `struct fstioc_info` is broad and mixes generic status with card-family-specific TE1 fields, so callers must honor `valid`.
- Study notes: the driver has largely moved normal link settings to generic HDLC ioctls; this header keeps the private management plane and legacy/board-specific controls.
