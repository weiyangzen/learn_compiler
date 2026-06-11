# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_platform.h

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_platform.h`
- Purpose: shared type definitions for platform capability tables, codec frequency tables, and the `hfi_platform` virtual-function interface.
- Important symbols: limits such as `MAX_FMT_ENTRIES`, `MAX_CAP_ENTRIES`, `MAX_CODEC_NUM`, `MAX_SESSIONS`; `struct raw_formats`, `struct hfi_plat_caps`, `struct hfi_platform_codec_freq_data`, `struct hfi_platform`.
- Dependencies: includes `hfi.h`, `hfi_plat_bufs.h`, `hfi_helper.h`, and V4L2 type definitions.
- Integration role: defines the schema used by both static capability tables (`hfi_platform_v4.c`, `hfi_platform_v6.c`) and runtime parsers/query helpers.
- Risks and study notes: fixed-size arrays cap how much firmware capability data can be represented; `hfi_plat_caps.valid` is documented as v1xx-only state, so readers should not assume it matters on later platforms.
