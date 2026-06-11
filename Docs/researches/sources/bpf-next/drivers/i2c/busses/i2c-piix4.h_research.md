# Research: sources/bpf-next/drivers/i2c/busses/i2c-piix4.h

Source group: `group-001913-655e0b181407`
Grouped report: `Docs/researches/groups/group-001913-655e0b181407_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-piix4.h`
- Purpose: shared local header for PIIX4/SB800 support code, primarily exposing register-offset macros and SB800 MMIO helper prototypes.
- Important symbols/config: register macros like `SMBHSTSTS` and `SMBSLVCNT` are defined relative to a local variable named `piix4_smba`; `struct sb800_mmio_cfg` carries `addr` plus `use_mmio`; prototypes export region request/release, transaction, and port selection helpers.
- Dependencies/integration/risks: tightly coupled to call sites in `i2c-piix4.c` and any namespace users expecting a local `piix4_smba`; the macros are convenient but fragile because they are not pure constants and silently depend on local scope naming.
