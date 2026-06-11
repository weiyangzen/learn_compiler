# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_plat_bufs.h

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_plat_bufs.h`
- Purpose: declares the v6 buffer-requirement parameter struct and the platform-specific buffer requirement calculator.
- Important symbols: `struct hfi_plat_buffers_params` carries geometry, codec, color formats, HFI version, VPP pipe count, and a session-type-specific union for decode/encode knobs; `hfi_plat_bufreq_v6()` is the exported calculator.
- Dependencies: uses `linux/types.h`, `hfi_helper.h`, `enum hfi_version`, and `struct hfi_buffer_requirements`.
- Integration role: provides the typed input contract for `hfi_platform` buffer sizing on newer hardware.
- Risks and study notes: the union means callers must populate fields consistent with `session_type`; wrong branch population can yield nonsensical sizes with no local validation.
