# Research: sources/bpf-next/tools/testing/selftests/powerpc/security/entry_flush.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/security/entry_flush.c`
Purpose: measures whether `powerpc/entry_flush` is actually flushing L1D by counting read misses around repeated syscall entry. It toggles debugfs knobs, disables DSCR prefetching, runs `syscall_loop()`, and compares observed misses against a heuristic threshold with and without the mitigation enabled. Dependencies: root, Power7+ PMU support, `flush_utils.*`, debugfs accessors from `utils.c`, and perf event helpers. Integration role: black-box validation that the kernel mitigation knob matches hardware-observable cache effects. Risks/study notes: thresholds are heuristic, so noisy systems can fail spuriously; the function mutates both `rfi_flush` and `entry_flush` and only restores them at the end, so early exit paths matter.
