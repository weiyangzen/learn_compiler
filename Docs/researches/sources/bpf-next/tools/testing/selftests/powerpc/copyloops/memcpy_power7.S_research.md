# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/memcpy_power7.S

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/memcpy_power7.S`
Purpose: POWER7-specific `memcpy` with optional VMX acceleration for larger copies. Important symbols are `memcpy_power7`, the VMX versus non-VMX branch controlled by `SELFTEST_CASE`, stream prefetch setup, and tail-call exits through `exit_vmx_ops`. Integration is with the benchmark/validation harness and local VMX entry/exit stubs; study notes are the large-copy thresholding and the separate relatively-aligned versus permute-based VMX loops.
