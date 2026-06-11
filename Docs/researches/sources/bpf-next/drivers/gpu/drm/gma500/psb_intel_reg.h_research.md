# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_reg.h

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_reg.h`
- Purpose: central MMIO register/bitfield map for gma500 Intel display blocks: GPIO/GMBUS, panel power, PFIT, DPLL, SDVO/LVDS/MIPI/DP, pipe stats, planes, cursors, sideband/DPIO, and interrupt-related display registers.
- Important symbols: `GMBUS*`, `PP_*`, `PFIT_*`, `DPLL_*`, `SDVO_*`, `PIPE*STAT`, `PIPE*CONF`, `PORT_HOTPLUG_*`, `DP*_AUX_CH_*`, MIPI DCS command values, and helper macros `PSB_MASK`, `SET_FIELD`, `GET_FIELD`, `_PIPE`.
- Dependencies/integration: consumed by driver code that performs raw register reads/writes (`psb_intel_sdvo.c`, `psb_irq.c`), so this header is effectively the hardware ABI for Poulsbo/Oaktrail/Cedartrail/MRST display programming.
- Risks: mixed platform generations share names but not always semantics; several fields require preserve masks before writes; many magic bit encodings and aliases make accidental misuse easy; typo-like names such as `PIPE_VSYNC_ENABL` are part of the source interface and must be handled carefully.
- Study notes: read it by subsystem rather than top-to-bottom; keep track of which blocks are SDVO-era versus MRST/MIPI versus Cedarview sideband/DP.
