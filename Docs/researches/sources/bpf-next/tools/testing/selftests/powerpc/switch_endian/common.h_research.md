# Research: sources/bpf-next/tools/testing/selftests/powerpc/switch_endian/common.h

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/switch_endian/common.h`
Purpose: shared minimal header for the switch-endian test. Important config: includes `ppc-asm.h`, `asm/unistd.h`, and defines `__NR_switch_endian` if missing. Integration role: keeps the raw assembly test independent of libc headers. Study note: syscall number fallback is ABI-sensitive.
