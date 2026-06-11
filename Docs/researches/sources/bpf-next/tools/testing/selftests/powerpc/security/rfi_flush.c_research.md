# Research: sources/bpf-next/tools/testing/selftests/powerpc/security/rfi_flush.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/security/rfi_flush.c`
Purpose: same measurement pattern as `entry_flush.c`, but for the `powerpc/rfi_flush` mitigation. It optionally disables `entry_flush` first, toggles `rfi_flush`, runs `syscall_loop()`, and checks L1D miss totals against thresholds. Dependencies: perf event helpers, debugfs helpers, DSCR control, and optional `entry_flush` support. Integration role: validates return-from-interrupt flush behavior through user-observable cache effects. Risks/study notes: if `entry_flush` exists it is forced off to isolate `rfi_flush`; noisy PMU measurements and early-return restore gaps are the main practical hazards.
