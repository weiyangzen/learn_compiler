# Research: sources/bpf-next/drivers/video/fbdev/sis/vstruct.h

Source group: `group-003501-c83da4db70e2`
Grouped report: `Docs/researches/groups/group-003501-c83da4db70e2_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/vstruct.h`
- Structural backbone for the SiS/XGI mode-setting subsystem. It defines timing table record layouts plus the large `struct SiS_Private` state container shared between the framebuffer driver and the lower-level mode code.
- Important symbols/configuration:
  - Timing/data record types such as `SiS_LCDData`, `SiS_TVData`, `SiS_LVDSData`, `SiS_St`, `SiS_Ext`, `SiS_Ext2`, `SiS_MCLKData`, and `SiS_VCLKData` describe ROM-/table-driven register programming inputs.
  - `CUT_*` constants define “special timing” IDs; `sis_main.c` persists and exposes these values, so their numeric stability matters.
  - `struct SiS_Private` contains:
    - Hardware identity, IO/MMIO addresses, ROM pointers, and framebuffer base/size.
    - Policy flags for ROM use, OEM paths, panel scaler, LCDA, EMI, Chrontel handling, custom panel data, and DDC quirks.
    - Cached mode/timing state used across set-mode flows.
    - Large numbers of pointers to timing tables, panel tables, TV tables, and custom panel data.
- Dependencies: relies on `bool`, Linux `__iomem`, and `SISIOADDRESS`/chip enums from `vgatypes.h`; consumers must populate table pointers from other source tables not shown here.
- Integration role:
  - This is the shared contract between the Linux driver shell and the chipset-specific mode engine. `sis_main.c` fills identity/policy fields, then lower-level routines read/write the rest during detection and mode set.
  - The struct also carries compatibility-sensitive state surfaced through ioctls, such as EMI/PDC-related fields and custom timing IDs.
- Risks:
  - Very large mutable struct with mixed ownership; many fields are conditionally meaningful depending on chip family, bridge type, or ROM layout.
  - Weak encapsulation: direct field mutation across layers makes invariants hard to track.
  - Numerous raw table pointers mean bad initialization can fail much later in unrelated mode-setting paths.
- Study notes:
  - For understanding the driver, split `SiS_Private` into roles: transport/addressing, policy flags, live mode state, and table-pointer registry.
  - The `CUT_*` block is worth memorizing because `sis_main.c` uses it repeatedly for panel/timing exceptions.
