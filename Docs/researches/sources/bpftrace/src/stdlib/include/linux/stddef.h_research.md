# Research: sources/bpftrace/src/stdlib/include/linux/stddef.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/include/linux/stddef.h`
Purpose: vendored Linux helper-macro header, not the C standard one. Important symbols: fallback `__always_inline`, `__struct_group`, `__DECLARE_FLEX_ARRAY`, `__counted_by*`, and `__kernel_nonstring`. Dependencies: `<linux/compiler_types.h>` and C/C++ preprocessor mode. Integration role: supports kernel-style struct layout macros used by other vendored Linux headers when compiling stdlib BPF C. Risks/study notes: C++ compatibility is explicitly handled with altered macro expansions; these macros affect layout semantics, so misuse can create verifier-visible size/alignment mismatches.
