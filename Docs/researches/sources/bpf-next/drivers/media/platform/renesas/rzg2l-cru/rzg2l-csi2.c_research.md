# Research: sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-csi2.c

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-csi2.c`
- Purpose: V4L2 subdevice driver for the Renesas RZ/G2L-family MIPI CSI-2 receiver, including D-PHY and link programming.
- Important symbols: `struct rzg2l_csi2_info` abstracts SoC-specific D-PHY behavior; `rzg2l_csi2_formats[]` lists supported sink/source mbus codes; `rzg2l_csi2_global_timings[]` and `rzv2h_s_hssettlectl[]` map lane rate to timing register values.
- Core flow: DT parsing discovers remote sensor and lane count; `pre_streamon` enables D-PHY, `s_stream(1)` powers the block, configures MIPI link + resets, then forwards stream-on to the remote source; `s_stream(0)` unwinds in reverse.
- Dependencies/integration: upstream in the media graph from CRU; relies on remote subdev `get_frame_desc`/`link_freq`, runtime PM, resets, and clocks.
- Risks: bandwidth calculation depends on remote link-frequency control support; stream sequencing is split across `pre_streamon`, `s_stream`, and `post_streamoff`, so failure handling is subtle; immutable link creation assumes the remote source sink pad index equals `RZG2L_CSI2_SINK`.
- Study notes: key reading path is `rzg2l_csi2_calc_mbps()` -> D-PHY enable -> `rzg2l_csi2_mipi_link_enable()` -> `rzg2l_csi2_s_stream()`.
