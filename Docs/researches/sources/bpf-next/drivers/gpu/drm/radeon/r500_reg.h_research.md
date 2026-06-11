# Research: sources/bpf-next/drivers/gpu/drm/radeon/r500_reg.h

Source group: `group-001783-e3392767fb41`
Grouped report: `Docs/researches/groups/group-001783-e3392767fb41_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/r500_reg.h`
- Purpose: register map/header for late R3xx/R4xx/R5xx, RS480/RS690/RS600, RV515/R520, and Avivo-era display/memory-controller blocks. It is pure ABI glue: numeric MMIO/PLL/MC offsets plus bitfield constants used by driver code elsewhere.
- Important symbols/configuration: `R300_*` covers pipe/tile/cache/MSAA setup; `RS480_*`/`RS690_*`/`RS600_*` describe integrated memory-controller and GART programming; `RV515_*`/`R520_*` define MC status/layout and channel-width discovery; `AVIVO_*` spans display controller, CRTCs, planes, cursors, LUTs, DAC/TMDS/LVDS transmitters, I2C/DDC GPIO, HPD, and vblank interrupts.
- Dependencies: consumed by Radeon driver C files through `RREG32`, `WREG32`, `RREG32_MC`, etc. The header itself has no code dependencies, but its constants are hardware-contract critical.
- Integration role: centralizes numeric interface definitions for init, modesetting, memory placement, hotplug, panel control, and cache/TLB management across multiple ASIC families.
- Risks: many values are family-specific but share similar names; mixing `R500`/`R600`/`R700` variants can silently hit wrong registers. Some comments explicitly note hardware quirks, e.g. R7xx “*_HIGH surface regs are backwards”. There are also legacy typos like `TRIANGE`, which are harmless if referenced consistently but easy to copy forward.
- Study notes: read this as grouped hardware domains, not linearly. For understanding callers, map register families to subsystems: MC/GART (`*_MC_*`), display pipe (`AVIVO_D1*`/`D2*`), external encoders (`TMDSA`, `LVTMA`, `DACA/B`), and GPIO/I2C/HPD.
