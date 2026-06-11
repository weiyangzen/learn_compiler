# Research: sources/bpf-next/drivers/gpu/drm/i915/display/vlv_dsi_pll_regs.h

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/vlv_dsi_pll_regs.h`
Purpose: register definitions and bit encodings for BXT/GLK DSI PLL and escape-clock programming. Important symbols are `BXT_MIPI_CLOCK_CTL`, `BXT_DSI_PLL_CTL`, `BXT_DSI_PLL_ENABLE`, the TX/RX divider field macros, ratio limits, and `BXT_REF_CLOCK_KHZ`. Integration role is to back `vlv_dsi_pll.c` with exact register ABI; risk is mostly correctness of bit placement and per-port field selection, especially since several fields are split across upper/lower pieces.
