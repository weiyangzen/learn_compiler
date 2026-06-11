# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/dw_dsi_reg.h

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/dw_dsi_reg.h`
- Purpose: register map and bit helpers for the DesignWare DSI host/PHY block.
- Important symbols/config: core power/reset, PHY test interface, video timing registers, video mode enums, and `dw_update_bits()` helper.
- Dependencies: MMIO read/write and bit macros.
- Integration role: single register definition source for `dw_drm_dsi.c`.
- Risks/study notes: `MASK(x)` is local and assumes `x > 0`; test interface register indices are chip-specific magic values rather than self-describing fields.
