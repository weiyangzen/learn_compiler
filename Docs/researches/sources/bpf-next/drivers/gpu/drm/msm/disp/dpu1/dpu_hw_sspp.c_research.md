# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_sspp.c

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_sspp.c`
- Purpose: main SSPP/source-pipe hardware programming for format, addresses, rectangles, pixel extension, CSC, scaler, QoS, CDP, multirect, debugfs, and per-core init.
- Important symbols: `dpu_hw_sspp_setup_format()` selects REC0/REC1 register banks, handles UBWC fetch config, and delegates detailed packing to `dpu_hw_setup_format_impl()`; `dpu_hw_sspp_setup_sourceaddress()` has special address/stride packing rules for solo vs multirect rect0/rect1; `_setup_layer_ops()` assigns ops based on feature bits and core version.
- Dependencies: tightly coupled to catalog feature bits (`DPU_SSPP_*`), `qcom_ubwc_cfg_data`, `msm_format`, shared helpers in `dpu_hw_util.c`, and debugfs support in `dpu_kms.c`.
- Integration role: this is the core per-plane hardware backend; `dpu_plane.c` calls these ops during atomic update to program fetch, format, scaling, QoS, and cache policy.
- Risks/study notes: `dpu_hw_sspp_setup_pe_config()` writes `SSPP_SW_PIX_EXT_C3_TB` from `lr_pe[3]` instead of `tb_pe[3]`, which looks suspicious; UBWC handling branches on encoder version up to `UBWC_6_0` and warns once on unknown versions; multirect programming assumes rect pairing semantics that higher layers must honor.
