# Research: sources/bpf-next/drivers/video/fbdev/nvidia/nv_hw.c

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_hw.c`
- Purpose: low-level NVIDIA hardware-state engine: lock/unlock, cursor visibility, FIFO arbitration calculation, PLL clock synthesis, extended state calculation/load/unload, PRAMIN/PGRAPH/PFIFO bring-up, and start-address programming.
- Important symbols: `NVLockUnlock()`, `NVShowHideCursor()`, arbitration families `nv4CalcArbitration()`, `nv10CalcArbitration()`, `nForceUpdateArbitrationSettings()`, clock solvers `CalcVClock()` / `CalcVClock2Stage()`, mode calculator `NVCalcStateExt()`, programming paths `NVLoadStateExt()`, `NVUnloadStateExt()`, `NVSetStartAddress()`.
- Dependencies: `struct nvidia_par`, `RIVA_HW_STATE`, MMIO access macros from `nv_local.h`, PCI config access for nForce cases, and architecture/chipset classification from `par->Architecture`/`par->Chipset`.
- Integration role: `nvidia.c` uses `NVCalcStateExt()` while composing a mode and `NVLoadStateExt()` / `NVUnloadStateExt()` during save-restore and modeset. This file is the central chipset-generation abstraction layer beneath the fb driver.
- Risks: very large body of chipset-specific magic constants and branchy initialization; arbitration math is heuristic and hard to validate; lots of register programming depends on exact architecture IDs; mistakes here would cause hangs or no display, not clean errors.
- Study notes: split reading into three layers: clock/arbitration helpers, state construction (`NVCalcStateExt()`), then state load/unload (`NVLoadStateExt()`); PRAMIN/PGRAPH setup differs sharply between `< NV_ARCH_10`, `NV_ARCH_10..30`, and `>= NV_ARCH_40`.
