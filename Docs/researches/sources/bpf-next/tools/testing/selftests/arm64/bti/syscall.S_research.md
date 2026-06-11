# Research: sources/bpf-next/tools/testing/selftests/arm64/bti/syscall.S

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/bti/syscall.S`
Purpose: raw syscall wrapper used by freestanding BTI tests. Important symbols are `syscall`, its BTI `c` landing pad, register shuffling from C-call ABI to Linux syscall ABI, and `svc #0`. Integration role: provides the minimal userspace/kernel boundary needed by the rest of the BTI harness. Study note: `w8` receives the syscall number from `w0`, then arguments are shifted down one register.
