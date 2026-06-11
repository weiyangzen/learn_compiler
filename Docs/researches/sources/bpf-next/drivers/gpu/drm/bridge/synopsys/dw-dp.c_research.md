# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-dp.c

Source group: `group-001619-5123573a3aed`
Grouped report: `Docs/researches/groups/group-001619-5123573a3aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-dp.c`
Purpose: Synopsys DesignWare DisplayPort transmitter core library. It binds MMIO, PHY, AUX, HPD, SDP, link training, and DRM bridge behavior for platform drivers that embed this IP.

Important symbols/configuration:
- Large register macro set defines controller, PHY, AUX, HPD, audio/SDP, and HDCP register fields.
- Core state:
  - `struct dw_dp`: bridge instance, regmap, PHY, clocks/reset, AUX channel, HPD work, link state, platform data, SDP allocation bitmap.
  - `struct dw_dp_link`: cached DPCD caps, negotiated rate/lanes, sink count, VSC SDP support, training state.
  - `struct dw_dp_bridge_state`: bridge atomic state carrying selected mode/bus format/color properties.
- Format handling:
  - `dw_dp_output_formats[]` maps media bus formats to DP video mapping, color format, bpc, and bpp.
  - `dw_dp_bridge_atomic_get_output_bus_fmts()` filters formats against sink capabilities, max_bpc, 4:2:0 rules, and bandwidth.
- Link management:
  - `dw_dp_link_parse()` reads DPCD/descriptor/sink count and derives caps.
  - `dw_dp_link_train_*()` implements full and fast link training with voltage swing/pre-emphasis updates via PHY + DPCD.
  - `dw_dp_link_downgrade()` lowers link rate if training fails and remaining bandwidth still fits the selected mode.
- Video programming:
  - `dw_dp_video_enable()` programs MSA, polarity, timing registers, TU parameters, hblank interval, and optional VSC SDP.
- AUX/HPD:
  - `dw_dp_aux_transfer()` issues up to 16-byte AUX/I2C transactions and waits on IRQ completion.
  - IRQ path handles HPD and AUX reply events; HPD defers to `dw_dp_hpd_work()`.
- Public entrypoint:
  - `dw_dp_bind()` allocates the bridge, sets up regmap/PHY/clocks/reset/AUX/IRQ, attaches bridge to encoder, and exports the symbol.

Dependencies/integration:
- Heavy use of DRM DP helpers, `drm_bridge_connector`, AUX helper APIs, PHY framework, regmap MMIO, platform resources.
- Designed as a reusable library called by SoC-specific drivers via `dw_dp_bind()` and platform data (`max_link_rate`, pixel mode).
- Bridge advertises `DETECT`, `EDID`, and `HPD` ops and creates the connector elsewhere through generic bridge code.

Risks:
- `dw_dp_video_need_vsc_sdp()` returns `-EINVAL` in a `bool` function when bridge state is missing; that coerces to `true` and is an implementation smell.
- `dw_dp_bind()` first allocates with `devm_kzalloc()` then overwrites `dp` with `devm_drm_bridge_alloc()`, leaving an unnecessary managed allocation.
- Some IRQ/reset/link transitions are timing-sensitive; failures in PHY/AUX training can cascade into mode validation or HPD behavior.
- SDP bank handling reserves bit 0 during enable without local explanation; study together with hardware SDP bank numbering.

Study notes:
- This is the central file for DP behavior: read it in layers: bind/init, AUX/HPD, link parsing/training, video setup, then bridge atomic hooks.
- The code assumes platform PHY driver exposes DP-specific `phy_configure()` semantics for rate/lanes/voltage settings.
