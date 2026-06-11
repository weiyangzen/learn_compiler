# Research: sources/bpf-next/tools/testing/selftests/powerpc/security/uaccess_flush.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/security/uaccess_flush.c`
Purpose: tests the `powerpc/uaccess_flush` mitigation using PMU-measured L1D misses around `uname()`-based uaccess syscalls. It disables `rfi_flush` and `entry_flush` to isolate the effect, toggles `uaccess_flush`, then compares misses against expected bounds. Dependencies: same as the other flush tests, but calls `syscall_loop_uaccess()`. Integration role: verifies that kernel user-access paths flush caches when configured. Risks/study notes: comment text still says “entry_flush” in places even though the knob is `uaccess_flush`; otherwise the structure mirrors the sibling mitigation tests.
