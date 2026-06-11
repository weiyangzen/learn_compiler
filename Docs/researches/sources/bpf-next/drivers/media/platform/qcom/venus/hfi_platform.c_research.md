# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_platform.c

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_platform.c`
- Purpose: common dispatcher for version-specific HFI platform data and helper wrappers for codec frequency and codec-mask queries.
- Important symbols: `hfi_platform_get()`, `hfi_platform_get_codec_vpp_freq()`, `hfi_platform_get_codec_vsp_freq()`, `hfi_platform_get_codec_lp_freq()`, `hfi_platform_get_codecs()`.
- Dependencies: depends on `hfi_plat_v4` and `hfi_plat_v6`, `core.h`, and version/core-identification macros like `IS_IRIS2_1`.
- Integration role: isolates the rest of the driver from direct knowledge of which platform table applies to a given HFI version.
- Risks and study notes: `hfi_platform_get_codec_vsp_freq()` mistakenly gates on `plat->codec_vpp_freq` before calling `codec_vsp_freq`; harmless if both are always populated, but it is a visible coupling bug. `hfi_platform_get_codecs()` applies an extra Iris2.1 VP8 mask after the platform callback.
