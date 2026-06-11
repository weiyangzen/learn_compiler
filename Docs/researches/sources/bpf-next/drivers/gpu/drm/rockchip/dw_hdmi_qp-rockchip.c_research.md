# Research: sources/bpf-next/drivers/gpu/drm/rockchip/dw_hdmi_qp-rockchip.c

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/dw_hdmi_qp-rockchip.c`
- Purpose: Rockchip glue for Synopsys DW HDMI QP, including GRF/VO-GRF programming, PHY configuration, HPD interrupt handling with debounce, and encoder state setup for newer SoCs.
- Important symbols: `struct rockchip_hdmi_qp`, `dw_hdmi_qp_rockchip_encoder_atomic_check()`, `dw_hdmi_qp_rockchip_bind()`, delayed `hpd_work`, per-SoC `rockchip_hdmi_qp_ctrl_ops`, `rk3576_hdmi_cfg`, `rk3588_hdmi_cfg`.
- Integration role: binds `dw_hdmi_qp` core into Rockchip DRM, adds IRQ glue for HPD, configures PHY output parameters through generic PHY `HDMI` options, and creates a bridge connector.
- Dependencies: DW HDMI QP bridge core, HDMI PHY framework, syscon/regmap, GPIO, workqueues, IRQ APIs, Rockchip encoder helpers.
- Notable behavior: FRL GPIO is forced low because FRL is not yet supported; encoder check pre-configures the HDMI PHY with `tmds_char_rate` and `bpc`, caching the last values.
- Risks: unbind only cleans encoder state and delayed work; resource lifetime depends on the underlying `dw_hdmi_qp` core and devm-managed allocations. HPD signaling is debounce-based and platform-specific, so incorrect GRF masks would give flaky hotplug behavior.
- Study notes: the main abstraction is `rockchip_hdmi_qp_ctrl_ops`, which cleanly isolates rk3576 vs rk3588 GRF/IRQ differences.
