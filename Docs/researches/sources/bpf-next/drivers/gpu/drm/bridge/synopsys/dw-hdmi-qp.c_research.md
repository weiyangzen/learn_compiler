# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-qp.c

Source group: `group-001619-5123573a3aed`
Grouped report: `Docs/researches/groups/group-001619-5123573a3aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-qp.c`
Purpose: Synopsys DW HDMI QP transmitter library. It provides DRM bridge operations, infoframe/audio programming, internal DDC/I2C access, optional CEC adapter glue, and platform bind/resume helpers for the newer QP HDMI IP.

Important symbols/configuration:
- `common_tmds_n_table[]` / `common_tmds_cts_table[]`: precomputed audio clocking values for common TMDS rates.
- Core state:
  - `struct dw_hdmi_qp`: DRM bridge, regmap, internal I2C adapter state, optional CEC state, PHY ops/data, TMDS rate cache, HPD behavior.
  - `struct dw_hdmi_qp_i2c`: serialized internal I2C engine with completion + interrupt status.
- Audio path:
  - `dw_hdmi_qp_set_audio_interface()`, `dw_hdmi_qp_set_channel_status()`, `dw_hdmi_qp_set_sample_rate()`.
  - Bridge HDMI-audio callbacks implement startup/shutdown/prepare for `hdmi-codec`-style use.
  - Dynamic `N` computation via `dw_hdmi_qp_compute_n()` when TMDS rate is not in the lookup table.
- Bridge display path:
  - `atomic_enable/disable` initialize PHY, set DVI/HDMI op mode, cache `tmds_char_rate`, and update connector infoframes.
  - `detect()` either uses PHY HPD or, with `no-hpd`, falls back to EDID/DDC probing.
  - Multiple `hdmi_write_*_infoframe()` / `clear_*_infoframe()` methods program packet scheduler registers.
- Internal I2C/DDC:
  - `dw_hdmi_qp_i2c_xfer()` handles EDID/SCDC-style traffic using the block’s I2C engine and IRQ-completion model.
  - DDC/CI address `0x37` is explicitly unsupported.
- Optional CEC:
  - Under `CONFIG_DRM_DW_HDMI_QP_CEC`, the file implements bridge CEC callbacks and IRQ handlers.
- Public entrypoints:
  - `dw_hdmi_qp_bind()`, `dw_hdmi_qp_suspend()`, `dw_hdmi_qp_resume()`.

Dependencies/integration:
- Depends on platform-supplied PHY ops via `dw_hdmi_qp_plat_data` from external headers.
- Uses regmap MMIO, DRM HDMI state/infoframe helpers, `hdmi-codec`, internal DDC bus, and optional connector-backed CEC helper APIs.
- Exposes a bridge with `DRM_BRIDGE_OP_HDMI`, audio, HDR DRM infoframe, SPD infoframe, detect/EDID, and optionally HPD/CEC.

Risks:
- `no-hpd` mode is explicitly incomplete for scrambling/high-rate HDMI; comment notes missing restrictions for modes above HDMI 1.4 TMDS limits.
- I2C engine only supports a subset of transactions; multi-byte DDC/CI is rejected.
- Audio disable intentionally keeps some packets active for compatibility; behavior is policy-heavy and sink-dependent.
- Several behaviors depend on platform PHY ops correctness; the bridge library does not validate much beyond mandatory callbacks.

Study notes:
- Read this file as four modules: bridge enable/EDID/infoframes, audio, internal I2C, optional CEC.
- `bridge.driver_private = hdmi` is used heavily; unlike some older bridge drivers, many callbacks recover state through that field rather than `container_of`.
