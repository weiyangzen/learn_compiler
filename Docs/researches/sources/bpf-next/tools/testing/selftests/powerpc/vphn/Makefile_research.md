# Research: sources/bpf-next/tools/testing/selftests/powerpc/vphn/Makefile

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/vphn/Makefile`
Purpose: build manifest for the VPHN associativity unpacking selftest. Important configuration: forces `-m64`, current-dir include path, and `-fno-strict-aliasing`; links only common harness. Integration role: wires a mostly userspace-parsing test into kselftest. Study note: no special runtime deps beyond PowerPC headers.
