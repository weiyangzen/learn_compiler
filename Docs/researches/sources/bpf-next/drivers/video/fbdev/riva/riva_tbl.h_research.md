# Research: sources/bpf-next/drivers/video/fbdev/riva/riva_tbl.h

Source group: `group-003496-a0943213d443`
Grouped report: `Docs/researches/groups/group-003496-a0943213d443_research.md`

## `sources/bpf-next/drivers/video/fbdev/riva/riva_tbl.h`
Purpose: static register initialization tables for NV3/NV4/NV10 families and bpp-specific PRAMIN/PGRAPH programming.

Important symbols/configuration:
- Global init tables: `RivaTablePMC`, `RivaTablePTIMER`, `RivaTableFIFO`.
- Architecture-specific tables: `nv3Table*`, `nv4Table*`, `nv10Table*`.
- BPP-specialized variants: `_8BPP`, `_15BPP`, `_16BPP`, `_32BPP`.
- `nv10tri05TablePGRAPH`: large fixed 3D state block for NV10 textured triangle setup.

Dependencies:
- Consumed exclusively by `riva_hw.c` via `LOAD_FIXED_STATE*` macros.

Integration role:
- Data source for `LoadStateExt()` and `UpdateFifoState()`. This file contains most of the chipset “firmware-like” fixed register programming.

Risks:
- Nearly all values are opaque magic constants, so maintenance requires external hardware knowledge.
- Endianness conditionals are partial and table-specific.
- Table-size arithmetic in `riva_hw.c` assumes `[N][2]` layout exactly; structural edits are easy to break.

Study notes:
- Best read alongside `LoadStateExt()`; that shows when each table is applied and how bpp/architecture select among them.
