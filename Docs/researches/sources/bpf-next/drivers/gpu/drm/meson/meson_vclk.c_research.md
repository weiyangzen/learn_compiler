# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_vclk.c

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_vclk.c`
- Purpose: Video clock generation logic for CVBS and HDMI/DMT outputs, programming the HDMI PLL, VID PLL divider, downstream VCLK/VCLK2 dividers, and encoder/HDMI-TX clock routing.
- Key symbols/config: `meson_vid_pll_set()`, `meson_venci_cvbs_clock_config()`, HDMI PLL parameter helpers (`meson_hdmi_pll_*`), static `params[]` table for supported VIC-like frequencies, frequency validation exports, and `meson_vclk_setup()`.
- Dependencies/integration: Called by CVBS and HDMI encoder code; writes HHI register map through `priv->hhi` and checks `meson_vpu_is_compatible()` and `priv->limits`. Uses `regmap_read_poll_timeout` to wait for PLL lock.
- Risks/study notes: This is one of the highest-risk files because it mixes hardcoded per-SoC PLL recipes, fractional clock derivation, alternate 1000/1001 clocks, and output-divider routing. DMT uses a generic PLL search path; VIC modes prefer table-driven known-good parameters. Missing support for some 2K/4K 10-bit paths is explicitly documented.
