# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_helper.h

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_helper.h`
- Purpose: master HFI protocol definition header: property IDs, event/error codes, codec/profile/format enums, packet payload structs, and version-sensitive helpers.
- Important symbols: vast constant space for `HFI_PROPERTY_*`, `HFI_VIDEO_CODEC_*`, `HFI_COLOR_FORMAT_*`, buffer types/modes, profile/level enums, `struct hfi_buffer_requirements`, and inline accessors like `hfi_bufreq_get_count_min()` that normalize layout differences across HFI versions.
- Dependencies/integration: nearly every Venus/HFI source depends on this header; it is effectively the firmware protocol schema plus compatibility shims.
- Risks/study notes: this is the key reference for decoding packet/property meaning; note explicitly version-specific quirks such as 4XX `hfi_buffer_requirements` field reinterpretation, which higher layers already compensate for.
