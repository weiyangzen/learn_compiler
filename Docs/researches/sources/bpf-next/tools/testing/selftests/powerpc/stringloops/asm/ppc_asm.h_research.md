# Research: sources/bpf-next/tools/testing/selftests/powerpc/stringloops/asm/ppc_asm.h

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/stringloops/asm/ppc_asm.h`
Purpose: compatibility shim mapping kernel assembly conventions/macros into this userspace test build. Important configuration: `_GLOBAL`, `CFUNC`, register aliases, `STACKFRAMESIZE`, and empty feature-section macros. Integration role: allows near-kernel assembly sources to compile outside the kernel tree with minimal edits. Risks/study notes: `CONFIG_ALTIVEC` is forced here, which affects conditional paths in assembly like `memcmp_64.S`.
