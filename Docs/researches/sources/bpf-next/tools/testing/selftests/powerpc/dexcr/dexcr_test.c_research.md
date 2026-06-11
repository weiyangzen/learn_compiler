# Research: sources/bpf-next/tools/testing/selftests/powerpc/dexcr/dexcr_test.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/dexcr_test.c`
Purpose: exercise prctl-based DEXCR editing, including set/clear, on-exec inheritance, invalid combinations, and fork/exec propagation. Important functions are `dexcr_prctl_aspect_test()` and `dexcr_prctl_onexec_test_child()`, with per-aspect wrappers for IBRTPD, SRAPD, and NPHIE. Integration relies on `dexcr.c` and self-reexec through `/proc/self/exe`; risk is that failures can come from either kernel prctl semantics or hardware feature availability, so the early skip gating matters.
