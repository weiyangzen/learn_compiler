# Research: sources/bpf-next/drivers/video/fbdev/riva/riva_hw.c

Source group: `group-003496-a0943213d443`
Grouped report: `Docs/researches/groups/group-003496-a0943213d443_research.md`

## `sources/bpf-next/drivers/video/fbdev/riva/riva_hw.c`
Purpose: architecture-neutral hardware backend for the RIVA family. It computes PLL/arbitration state, abstracts chip differences via function pointers, initializes fixed-function engines, and loads/unloads extended display state.

Important symbols/configuration:
- Busy/lock/cursor helpers: `nv3Busy`, `nv4Busy`, `nv10Busy`, `nv3LockUnlock`, `nv4LockUnlock`, `ShowHideCursor`.
- Arbitration calculators: `nv3*`, `nv4*`, `nv10*`, `nForceUpdateArbitrationSettings()`.
- Clock/mode programming: `CalcVClock()`, `CalcStateExt()`.
- State transition core: `LoadStateExt()`, `UnloadStateExt()`, `UpdateFifoState()`.
- Chip discovery: `nv3GetConfig`, `nv4GetConfig`, `nv10GetConfig`, `RivaGetConfig`.

Dependencies:
- `riva_hw.h` ABI/types/macros.
- `riva_tbl.h` fixed init tables.
- `nv_type.h` chipset constants.
- PCI config reads for integrated/nForce memory sizing and clocks.

Integration role:
- Supplies the implementation behind the `RIVA_HW_INST` function pointers consumed by `fbdev.c`.
- Encapsulates the architecture split between NV3/NV4/NV10+ families while keeping fbdev call sites mostly uniform.

Risks:
- Very large volume of magic-number register programming; almost no symbolic field names once inside the load/save path.
- Save/load asymmetry is visible for NV20/NV30-class paths: `LoadStateExt()` writes modern `0x820/0x850/...` PGRAPH offsets/pitches for newer chips, while `UnloadStateExt()` still reads the older `0x640/0x670/...` locations.
- Arbitration logic is heuristic and opaque; failures fall back to canned values rather than explicit error reporting.
- Several loops busy-wait indefinitely or near-indefinitely on hardware state.

Study notes:
- Treat `RIVA_HW_INST` as the driver ABI: this file fills the vtable and register pointers; `fbdev.c` uses that contract.
- `CalcStateExt()` is the main mode-synthesis routine worth tracing after `rivafb_check_var()`.
