# Research: sources/bpf-next/drivers/gpu/drm/imx/ipuv3/parallel-display.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/parallel-display.c`
- Purpose: parallel display bridge/encoder driver for i.MX, with DRM bridge bus-format negotiation.
- Important symbols/config: `imx_pd_bus_fmts`; bridge callbacks for input/output bus format negotiation and atomic check; optional legacy `interface-pix-fmt` DT property overrides negotiated formats.
- Dependencies: DRM bridge/connector helpers, OF bridge lookup or legacy bridge creation, and `imx_drm_encoder_parse_of()`.
- Integration role: inserts a lightweight bridge between the IPUv3 encoder and the downstream panel/bridge, while populating `imx_crtc_state` with bus flags/format.
- Risks: it accepts only a fixed supported format set; legacy DT override can intentionally mismatch upstream/downstream formats to preserve swizzled hardware setups.
- Study note: this is mostly negotiation glue; the meaningful state transfer is `bridge_state->input_bus_cfg.format` into `imx_crtc_state`.
