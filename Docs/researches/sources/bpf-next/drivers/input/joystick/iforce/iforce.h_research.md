# Research: sources/bpf-next/drivers/input/joystick/iforce/iforce.h

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/iforce/iforce.h`
- Purpose: shared declarations, constants, and transport abstraction for the I-Force subsystem.
- Important symbols/config: protocol command constants (`FF_CMD_*`), effect/resource flag bits, `struct iforce_core_effect`, `struct iforce_device`, `struct iforce_xport_ops`, `struct iforce`; helper macros `HI`, `LO`, `HIFIX80`, `XMIT_INC`.
- Dependencies/integration: included by all I-Force implementation files; exports public helper prototypes and transport driver externs.
- Risks/study notes: `TIME_SCALE(a)` is currently identity, so any device-specific time scaling would need to be centralized here; only `FF_MOD1/2` resources are modeled, which constrains effect representation.
