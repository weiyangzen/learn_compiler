# Research: sources/bpf-next/tools/testing/selftests/powerpc/include/utils.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/include/utils.h`
Purpose: shared utility API, feature probes, parse/file helpers, failure/skip macros, and signal-handler wrappers. Important content includes the `FAIL_IF*`/`SKIP_IF*` macro family, HWCAP helpers, auxiliary vector helpers, constants for POWER9/POWER10 feature bits, and the architecture-specific `UCONTEXT_*` accessors. Integration is nearly universal across the powerpc suite; risk is that many tests depend on its exact skip/fail semantics and on local implementations from unseen `utils.c`.
