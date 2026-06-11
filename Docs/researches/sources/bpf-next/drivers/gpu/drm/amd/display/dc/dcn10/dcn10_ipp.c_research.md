# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_ipp.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_ipp.c`
Very small constructor/destructor implementation for the input-pixel-processor block. `dcn10_ipp_destroy()` frees the enclosing `dcn10_ipp`, while `dcn10_ipp_construct()` and `dcn20_ipp_construct()` only wire context, instance, vtable, and register metadata; the DCN10 and DCN20 vtables are currently identical. Study note: visible behavior is lifecycle-only, so actual cursor/format programming for IPP is implemented outside this file.
