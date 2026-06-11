# Research: sources/bpf-next/drivers/gpu/drm/radeon/evergreend.h

Source group: `group-001779-ef5886337198`
Grouped report: `Docs/researches/groups/group-001779-ef5886337198_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/evergreend.h`
- Purpose: giant hardware definition header for Radeon Evergreen/Cayman-era GPUs. It is mostly MMIO register addresses, bitfield pack/unpack macros, packet encodings, and hardware limits used by command submission, display, memory controller, VM, DMA, audio, thermal, and power-management code.
- Important symbols/configuration: top-level capability constants like `EVERGREEN_MAX_*`; “golden” `GB_ADDR_CONFIG` defaults per ASIC; register blocks such as `GENERAL_PWRMGT`, `SCLK_PWRMGT_CNTL`, `RLC_*`, `GRBM_*`, `VM_*`, `IH_*`, `DMA_*`; PM4 packet builders `PACKET0/2/3`; async DMA packet encodings; many typed bitfield helpers like `S_028040_*`, `G_028040_*`, `C_028040_*` for register programming.
- Dependencies/integration: pure preprocessor surface with no functions. Other Radeon driver units consume these macros to read/write registers and build command streams; this file is effectively part of the driver’s hardware ABI to the GPU.
- Risks: no type safety; many macros rely on callers passing already-range-checked values. Reused/common names like `RESET`, `BYPASS`, `ENABLE_*` can collide across includes. Bitfield programming is error-prone because endianness, shifts, and register families are encoded only by convention. Duplicated register families and near-identical macros also raise copy/paste risk.
- Study notes: read it by subsystem, not linearly: clocks/PM, GRBM/CP, VM/MC, display/audio, CB/DB/SQ/TCP, DMA, then packet formats. The `S_/G_/C_` macros are especially useful for reverse-mapping register writes in other files.
