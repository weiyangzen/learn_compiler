# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dpi_regs.h

Source group: `group-001705-61e3fcd95945`
Grouped report: `Docs/researches/groups/group-001705-61e3fcd95945_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dpi_regs.h`
- Purpose: register and bitfield definitions for MediaTek DPI and DPINTF timing/output blocks.
- Important symbols/config: defines control/status/timing registers (`DPI_CON`, `DPI_OUTPUT_SETTING`, `DPI_SIZE`, porch/sync registers), plus variant-specific bits for DPI vs DPINTF (`DPI_INPUT_2P_EN`, `DPINTF_INPUT_2P_EN`, alternate masks/shifts).
- Dependencies/integration: consumed by `mtk_dpi.c` for all low-level programming, including test-pattern debugfs support.
- Risks: several macros intentionally overload the same register space for different IP generations; correct interpretation depends on `mtk_dpi_conf`, so header use without matching config data is error-prone.
- Study notes: the header mirrors the main driver structure well: output settings, framebuffer/timing geometry, color limits, matrix selection, then pattern/debug support.
