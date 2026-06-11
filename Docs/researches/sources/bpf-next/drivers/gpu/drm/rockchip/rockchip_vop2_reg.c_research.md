# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_vop2_reg.c

Source group: `group-001803-cf4b390b7ee4`
Grouped report: `Docs/researches/groups/group-001803-cf4b390b7ee4_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_vop2_reg.c`
Purpose: SoC description and control logic for Rockchip VOP2 display engines. The file mixes static hardware capability tables with the runtime helpers that program interface muxing, layer mixing, alpha blending, delays, and platform-driver registration.

Important symbols/configuration: `formats_*` and `format_modifiers*` define per-window pixel-format and AFBC support; `rk3568_vop_*_regs` / `rk3576_vop_*_regs` map logical `VOP2_WIN_*` fields to hardware `reg_field`s, with `.reg = 0xffffffff` marking unsupported features; `rk3568_vop_video_ports`, `rk3576_vop_video_ports`, `rk3588_vop_video_ports` describe VP limits/LUT sizes/delay budgets; `rk*_vop_win_data` encodes plane topology, VP routing masks, AXI IDs, scaling limits, rotations, and plane type; `rk*_regs_dump` gives debug dump regions; `rk*_vop_ops` plugs SoC-specific `setup_intf_mux`, background-delay, and overlay programming into `vop2_data`; `vop2_dt_match` binds DT compatibles to those descriptors.

Dependencies/integration: depends heavily on `rockchip_drm_vop2.h` for register macros, enums, structure layouts, and helpers like `vop2_readl`, `vop2_writel`, `vop2_vp_write`, `vop2_cfg_done`, `vop2_cluster_window`; integrates with DRM atomic plane/CRTC state, `regmap` GRF writes, and Linux component framework.

Runtime logic: `rk3568_set_intf_mux`, `rk3576_set_intf_mux`, and `rk3588_set_intf_mux` compute interface clocking/mux/polarity differently per generation; `vop2_parse_alpha`, `vop2_setup_cluster_alpha`, and `vop2_setup_alpha` convert DRM blend state into hardware alpha-control words; `rk3568_vop2_setup_layer_mixer` handles shared layer/port mux registers with polling and locking because multiple VPs share the same overlay state; rk3576 simplifies this with per-VP overlay registers.

Risks: this is hardware-table-heavy code with many magic offsets/bitfields, so copy/paste mistakes are easy and failures are device-specific; the alpha control union relies on compiler bitfield layout matching the hardware contract; overlay migration on rk3568/rk3588 is concurrency-sensitive and guarded with explicit polling of old config state; AXI ID comments for rk3576 describe hard failure modes if invalid IDs are used.

Study notes: read this as two layers: first the static capability database (`vop2_data` trees), then the small set of runtime state-programming helpers. The `.ops` and `vop2_dt_match` tables are the entry points tying both together.
