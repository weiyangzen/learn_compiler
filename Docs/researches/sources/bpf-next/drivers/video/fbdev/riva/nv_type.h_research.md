# Research: sources/bpf-next/drivers/video/fbdev/riva/nv_type.h

Source group: `group-003496-a0943213d443`
Grouped report: `Docs/researches/groups/group-003496-a0943213d443_research.md`

## `sources/bpf-next/drivers/video/fbdev/riva/nv_type.h`
Purpose: chipset-ID alias header. It normalizes `(vendor << 16) | device` constants into readable `NV_CHIP_*` names for use in setup/configuration code.

Important symbols/configuration:
- Named constants for RIVA 128 through GeForce4/FX-era parts.
- Placeholder-style numeric aliases such as `NV_CHIP_0x01F0`, `NV_CHIP_0x0180`, etc., where no descriptive macro name exists.

Dependencies:
- Relies on PCI ID macros from Linux PCI headers included by consumers.

Integration role:
- Used by `nv_driver.c` and `riva_hw.c` to special-case integrated/nForce parts and laptop/mobile variants.

Risks:
- Static list can drift from actual PCI ID coverage in `fbdev.c`.
- Naming is inconsistent (`GEFORCE_256` vs `GEFORCE_SDR` style elsewhere), so matching logic must follow numeric identity, not name intuition.

Study notes:
- This file is data-only; its value is in making the chipset conditionals in the C files readable.
