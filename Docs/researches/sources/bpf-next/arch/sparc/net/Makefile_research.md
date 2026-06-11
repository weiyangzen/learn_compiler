# Research: sources/bpf-next/arch/sparc/net/Makefile

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/net/Makefile`
Purpose: kbuild selection for SPARC BPF JIT objects. Important configuration: always builds `bpf_jit_comp_$(BITS).o` when `CONFIG_BPF_JIT=y`, and adds `bpf_jit_asm_32.o` only for 32-bit builds. Integration role: dispatches between separate 32-bit and 64-bit JIT implementations. Risk/study note: object split implies helper stubs exist only on sparc32, while sparc64 is fully C-emitted.
