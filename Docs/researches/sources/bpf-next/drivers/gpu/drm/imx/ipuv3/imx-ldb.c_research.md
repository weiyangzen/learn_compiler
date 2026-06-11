# Research: sources/bpf-next/drivers/gpu/drm/imx/ipuv3/imx-ldb.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/imx-ldb.c`
- Purpose: LVDS display bridge driver for i.MX53/i.MX6, including split-mode handling, bus-format interpretation, clock routing, and encoder/bridge attachment.
- Important symbols/config: `ldb_ctrl` bitfield mirrors `IOMUXC_GPR2`; `imx_ldb_encoder_atomic_mode_set()` computes serial/DI clocks and VSYNC polarity; DT bus-format parsing via `fsl,data-mapping` and `fsl,data-width`; optional external LVDS mux support through `bus_mux`.
- Dependencies: regmap/syscon, DRM bridge/connector helpers, clock framework, device tree graph, and `imx_drm_encoder_parse_of()`.
- Integration role: component bind creates LVDS encoders, attaches the downstream panel/bridge, and feeds bus format plus DI pin metadata into the CRTC atomic check path.
- Risks: dual-channel mode silently ignores the second output child; many behaviors depend on DT correctness; clock parent switching/restoration is delicate and mux-index dependent.
- Study note: `imx_ldb_encoder_enable()` and `_atomic_mode_set()` together define the actual LVDS routing model; read both, not just the mode-set path.
