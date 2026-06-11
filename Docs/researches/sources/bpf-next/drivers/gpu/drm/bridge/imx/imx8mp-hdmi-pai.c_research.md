# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8mp-hdmi-pai.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/imx8mp-hdmi-pai.c`
- Purpose: i.MX8MP HDMI Parallel Audio Interface block that plugs audio callbacks into Synopsys DW-HDMI platform data.
- Important symbols/config: `imx8mp_hdmi_pai_enable()` sets channel count, watermarks, and bit-field selection for IEC60958 vs PCM; `bind()` injects `enable_audio`, `disable_audio`, and `priv_audio` into `dw_hdmi_plat_data`.
- Dependencies/integration: component framework, regmap MMIO clocked by `"apb"`, runtime PM, DW-HDMI audio callback ABI, ALSA IEC958 bit definitions.
- Risks/study notes: PCM path only really handles 24/32-bit framing assumptions noted in comments; enable path bails out silently on PM runtime failure.
