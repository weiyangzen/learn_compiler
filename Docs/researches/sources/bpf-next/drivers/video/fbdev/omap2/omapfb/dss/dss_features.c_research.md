# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dss_features.c

Source group: `group-003492-30035d011354`
Grouped report: `Docs/researches/groups/group-003492-30035d011354_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dss_features.c`
- Purpose: central SoC feature database for DSS generations, exposing supported displays/outputs/color modes/overlay caps, register field layouts, clock-source names, parameter limits, and boolean feature flags.
- `struct omap_dss_features` is the master table type; `omap_current_dss_features` is a global pointer selected by `dss_features_init(enum omapdss_version)`.
- The file encodes per-generation differences: register field bit positions (`omap2_dss_reg_fields`, `omap4_dss_reg_fields`, etc.), parameter ranges (`FEAT_PARAM_DSS_FCK`, `FEAT_PARAM_DSI_FCK`, `FEAT_PARAM_DSIPLL_LPDIV`, line widths), supported outputs/displays, rotation types, and overlay capabilities.
- Boolean hardware quirks/capabilities are represented in per-SoC feature lists, e.g. `FEAT_DPI_USES_VDDS_DSI`, `FEAT_DSI_PLL_PWR_BUG`, `FEAT_DSI_GNQ`, `FEAT_DSI_PHY_DCC`, `FEAT_FIFO_MERGE`.
- Exported query functions such as `dss_feat_get_param_max()`, `dss_feat_get_supported_displays()`, `dss_feat_get_clk_source_name()`, and `dss_has_feature()` are used throughout `dss.c`, `dpi.c`, and `dsi.c` to branch on SoC behavior rather than open-coding version checks.
- Risks: all consumers trust the selected feature table; a wrong `omapdss_version` or misclassified SoC would corrupt clock limits, register field writes, and output availability.
