# Research: sources/bpf-next/drivers/gpu/drm/i915/display/icl_dsi_regs.h

Source group: `group-001646-258903585231`
Grouped report: `Docs/researches/groups/group-001646-258903585231_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/icl_dsi_regs.h`
- Purpose: MMIO register map and bitfield definitions for Gen11+ DSI/DPHY/transcoder command transport and timeout programming.
- Important symbols: clock-div registers `ICL_DSI_ESC_CLK_DIV()`, `ICL_DPHY_ESC_CLK_DIV()`, ADL `ADL_MIPIO_DW()`; command path `DSI_CMD_FRMCTL`, `DSI_CMD_TXCTL`, `DSI_CMD_TXHDR`, `DSI_CMD_TXPYLD`, `DSI_CMD_RXCTL`, `DSI_LP_MSG`; timing/timeout regs `DSI_*_TIMING_PARAM`, `DSI_HSTX_TO`, `DSI_LPRX_HOST_TO`, `DSI_TA_TO`; transcoder config bits in `DSI_TRANS_FUNC_CONF`.
- Dependencies/config: built on generic display register helpers and port/transcoder indexing macros.
- Integration role: provides the ABI consumed by `icl_dsi.c` for packet credits, LP/HS mode changes, transcoder enable/configuration, and port-specific DPHY setup.
- Risks: there are multiple similar register families split by port vs transcoder; mixing `_PORT` and `_DSI` addressing or misusing width/shift macros would break link bring-up in non-obvious ways.
- Study notes: pair this file with `icl_dsi.c` helper names; most implementation complexity is just careful composition of these bitfields.
