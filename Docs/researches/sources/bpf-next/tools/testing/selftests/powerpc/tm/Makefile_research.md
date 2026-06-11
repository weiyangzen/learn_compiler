# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/Makefile

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/Makefile`
Purpose: build manifest for transactional memory selftests. Important configuration: global `-mhtm`, per-target pthread/64-bit/VSX flags, explicit assembly dependency `tm-syscall-asm.S`, and TM signal context tests linked with `tm-signal.S`. Integration role: centralizes ISA/toolchain requirements for HTM-related tests. Risks/study notes: many binaries are 64-bit-only or require VSX/Altivec; build failures can reflect toolchain support gaps.
