# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_platform_v4.c

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_platform_v4.c`
- Purpose: supplies static v4 platform capability tables and codec frequency data, with a separate reduced `caps_lite` profile for lite hardware.
- Important symbols: `caps[]`, `caps_lite[]`, `get_capabilities()`, `get_codecs()`, `codec_freq_data[]`, `codec_freq_data_lite[]`, and final `hfi_plat_v4`.
- Dependencies: uses `core.h`, `hfi_platform.h`, `is_lite(core)`, HFI capability/profile/color-format constants, and V4L2 pixel format IDs.
- Integration role: fallback/static capability source for v4 hardware and the source of VPP/VSP/low-power frequency coefficients used by PM/load scaling.
- Risks and study notes: tables are hand-authored policy, not parsed from firmware, so stale caps/frequency entries can diverge from actual silicon or firmware revisions. `get_codecs()` derives masks by iterating the capability table rather than maintaining a separate source of truth.
