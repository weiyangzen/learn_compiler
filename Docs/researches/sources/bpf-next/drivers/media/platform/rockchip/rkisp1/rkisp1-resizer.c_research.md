# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-resizer.c

Source group: `group-002207-ae549b6e212a`
Grouped report: `Docs/researches/groups/group-002207-ae549b6e212a_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-resizer.c`
Purpose: V4L2 subdevice for RKISP1 mainpath/selfpath resizers. It manages pad formats/crop state, programs optional dual-crop hardware, and configures scaler ratios/LUT/shadow updates when streaming starts or stops.

Important symbols and flow:
- `rkisp1_rsz_yuv_src_formats[]` constrains resizer-supported YUV source codes to YUV422 and YUV420, with chroma subsampling divisors.
- `struct rkisp1_rsz_config` plus `rkisp1_rsz_config_mp/sp` encode path-specific size limits and dual-crop register mappings.
- `rkisp1_dcrop_config()` programs crop registers unless the crop matches the full sink frame; `rkisp1_dcrop_disable()` clears mode bits and triggers sync/async shadow update.
- `rkisp1_rsz_config()` derives luma/chroma input/output sizes from sink crop and src format, disables the scaler for Bayer input, and only enables scaling when either luma or chroma dimensions change.
- `rkisp1_rsz_s_stream()` chooses synchronous vs asynchronous shadow updates based on whether the sibling path is already streaming.

Dependencies and integration:
- Depends on `rkisp1-common.h` helpers such as `rkisp1_mbus_info_get_by_code()`, `rkisp1_cap_enum_mbus_codes()`, `rkisp1_sd_adjust_crop()`, and feature checks like `rkisp1_has_feature(..., DUAL_CROP)` / `SELF_PATH`.
- Exposes two media pads and participates in pipeline negotiation between ISP output and capture nodes.

Risks:
- `rkisp1_rsz_calc_ratio()` divides by `(len - 1)`; correctness relies on caller-enforced minimum dimensions staying above 1.
- Selfpath sink format is hard-forced to `MEDIA_BUS_FMT_YUYV8_2X8`; userspace assumptions about broader sink-format support would be wrong.
- `rkisp1_rsz_init_state()` uses local variable names `sink_fmt`/`src_fmt` opposite to the pad it fetches first; behavior is still coherent, but the code is easy to misread during maintenance.
- Dual-crop is intentionally disabled for mainpath Bayer and on hardware without `DUAL_CROP`; format/crop behavior therefore varies materially by path and feature set.

Study notes:
- The scaler is used both for resize and for YUV subsampling conversion.
- Shadow-update timing is a key hardware detail: when both paths run, register updates may need asynchronous application to avoid disturbing the active sibling path.
