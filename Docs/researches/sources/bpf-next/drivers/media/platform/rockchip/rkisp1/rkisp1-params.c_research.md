# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-params.c

Source group: `group-002207-ae549b6e212a`
Grouped report: `Docs/researches/groups/group-002207-ae549b6e212a_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-params.c`
Purpose: V4L2 meta-output node for programming RKISP1 ISP parameters. It accepts either a fixed `struct rkisp1_params_cfg` layout or an extensible block-based `struct rkisp1_ext_params_cfg`, copies queued userspace buffers into private scratch memory, and applies them from ISR/pre/post-configure paths to hardware registers.

Important symbols and flow:
- `rkisp1_params_formats[]`, `rkisp1_params_get_format_info()`: expose `V4L2_META_FMT_RK_ISP1_PARAMS` and `V4L2_META_FMT_RK_ISP1_EXT_PARAMS`.
- Per-block writers implement most ISP modules: DPCC, BLS, LSC, FLT, BDM, SDG/GOC, CTK, AWB gain/meas, AEC, histogram, AFM, DPF, CPROC, IE, compand, WDR.
- `struct rkisp1_params_ops` selects ISP-version-specific implementations (`rkisp1_v10_params_ops` vs `rkisp1_v12_params_ops`) for LSC table packing, gamma-out, AWB/AEC/HST/AFM programming.
- Fixed-format application is split into `rkisp1_isp_isr_other_config()`, `rkisp1_isp_isr_lsc_config()`, and `rkisp1_isp_isr_meas_config()`. Extensible format uses `rkisp1_ext_params_handlers[]` plus group masks so LSC can be deferred until post-start.
- Queueing is standard vb2 meta-output: `buf_prepare` copies payload into `params_buf->cfg`; ISR consumes the head buffer and completes it with `sequence = frame_sequence + 1`.

Dependencies and integration:
- Depends heavily on register/mask macros from `rkisp1-regs.h` and types/helpers from `rkisp1-common.h`, plus media UAPI structs from `v4l2-isp.h`.
- Integrates with the ISP frame interrupt via `rkisp1_params_isr()`, with startup sequencing via `rkisp1_params_pre_configure()` and `rkisp1_params_post_configure()`, and with V4L2 control exposure via `RKISP1_CID_SUPPORTED_PARAMS_BLOCKS`.
- Extensible blocks are feature-gated through `params->rkisp1->info->features`.

Risks:
- Several mode setters preserve unrelated enable bits by read/modify/write, which is necessary but makes correctness sensitive to exact masks.
- `rkisp1_dpf_config()` uses `rkisp1_param_set_bits()` on `RKISP1_CIF_ISP_DPF_MODE`; flags that should be cleared on reconfiguration are not explicitly cleared here, so stale DPF mode bits can persist.
- `rkisp1_hst_enable_v10()` and `rkisp1_hst_enable_v12()` compute a new mode value, then call `rkisp1_param_set_bits()` instead of a plain write; that OR-based update may fail to clear the previous histogram mode.
- `rkisp1_params_pre_configure()` unconditionally sets histogram enable bits through the v10 register constant `RKISP1_CIF_ISP_HIST_PROP_V10`, even though v12 has separate histogram control registers; this is worth auditing.
- Extensible block walking trusts prior validation for block size/type safety; local iteration does not guard against malformed `header.size` or out-of-range `header.type`.

Study notes:
- This file is the main “ISP tuning application” layer, not just plumbing.
- The block-group split is important: LSC programming can require the ISP to be fully enabled first.
- `enabled_blocks` tracks enable/disable state only for extensible blocks, so behavior differs slightly between fixed and extensible formats.
