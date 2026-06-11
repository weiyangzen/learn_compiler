# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-scaler.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-scaler.c`
- Purpose: programs the DCSS scaler blocks for three channels, including coefficient generation, format/resolution setup, chroma positioning, and late writeout of enable bits from IRQ context.
- Important symbols/config: `struct dcss_scaler_ch`; fixed-point filter machinery (`mult_q`, `div_q`, `exp_approx_q`); Gaussian and nearest-neighbor coefficient generation; `dcss_scaler_setup()` is the main public entrypoint.
- Dependencies: DRM format metadata, ctxld write interface, and DCSS channel ownership from plane code.
- Integration role: plane updates call `dcss_scaler_set_filter()`, `dcss_scaler_setup()`, and `dcss_scaler_ch_enable()`; `dcss_scaler_write_sclctrl()` is deferred/IRQ-safe control-register emission.
- Risks: coefficient programming is highly hardware-packed and phase-sensitive; incorrect chroma location or dimension handling would produce subtle color/phase artifacts; `dcss_scaler_ch_enable()` only marks control dirty, so correct later `write_sclctrl()` execution is required.
- Study note: treat this as two layers: math/filter design and register packing. Most bugs will come from their boundary, not the Gaussian math alone.
