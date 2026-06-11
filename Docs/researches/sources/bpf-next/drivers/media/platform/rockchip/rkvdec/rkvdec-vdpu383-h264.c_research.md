# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu383-h264.c

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu383-h264.c`
- Purpose: VDPU383-specific H.264 backend with a different private PPS/SPS packet format and a different register/link-start sequence than VDPU381.
- Important symbols: enlarged `struct rkvdec_pps` embeds field-order counts and DPB bitmasks; helpers `set_field_order_cnt()` and `set_dec_params()` pre-expand DPB state; `struct rkvdec_h264_ctx` carries `struct vdpu383_regs_h26x`; ops are exported as `rkvdec_vdpu383_h264_fmt_ops`.
- Dependencies/integration: depends on H.264 common helpers, CABAC tables, RCB allocator, and `rkvdec-vdpu383-regs.h`; `config_registers()` writes both RCB address and size because VDPU383 expects `rcb_info[]` entries rather than plain base addresses.
- Risks/study notes: this backend’s hardware packet is much less normalized than VDPU381’s, so field widths/order matter a lot; startup goes through `rkvdec->link` (`VDPU383_LINK_TIMEOUT_THRESHOLD`, `VDPU383_LINK_IP_ENABLE`, `VDPU383_LINK_DEC_ENABLE`) instead of a single legacy interrupt register.
