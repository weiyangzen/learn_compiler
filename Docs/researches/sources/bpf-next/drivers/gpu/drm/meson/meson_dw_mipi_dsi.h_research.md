# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_dw_mipi_dsi.h

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_dw_mipi_dsi.h`
- Purpose: Register offsets and bitfield definitions for the Meson DSI top block sitting around the DW MIPI DSI core.
- Key symbols/config: SW reset bits, clock gate bits, top control register color-mode/packing selectors, VENC input width constants, DPI color format constants, and interrupt/memory power-down register offsets.
- Dependencies/integration: Used by `meson_dw_mipi_dsi.c` to reset the DSI wrapper, enable sys/pixel clocks, power up SRAM, and program DPI/VENC color ordering.
- Risks/study notes: Most documented fields are unused here; only a subset is programmed. The comments matter because the driver writes composed values with `FIELD_PREP`, so width/order mismatches would misconfigure panel output.
