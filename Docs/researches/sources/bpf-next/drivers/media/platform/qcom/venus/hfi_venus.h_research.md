# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_venus.h

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_venus.h`
- Purpose: minimal public header for HFI transport lifecycle helpers.
- Important symbols: `venus_hfi_create()`, `venus_hfi_destroy()`, `venus_hfi_queues_reinit()`.
- Dependencies: only forward-declares `struct venus_core`.
- Integration role: lets core bring up or tear down the Venus HFI backend without exposing internal transport state.
- Risks and study notes: intentionally thin; behavior is defined entirely in `hfi_venus.c`.
