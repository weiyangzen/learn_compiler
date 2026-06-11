# Research: sources/bpf-next/fs/nls/nls_ucs2_data.h

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_ucs2_data.h`
Declares the compressed Unicode uppercase-conversion data used by the UCS-2 helpers. Important symbols are `struct UniCaseRange`, `NlsUniUpperTable[512]`, and `NlsUniUpperRange[]`. Integration role is shared data declaration for `nls_ucs2_utils.c/.h`; no runtime logic lives here. Study note: the range table stores per-range signed deltas, so callers must interpret values as offsets added to the original `wchar_t`.
