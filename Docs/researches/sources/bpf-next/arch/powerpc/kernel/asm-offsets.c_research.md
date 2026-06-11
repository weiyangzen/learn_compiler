# Research: sources/bpf-next/arch/powerpc/kernel/asm-offsets.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/asm-offsets.c`
- Purpose: build-time offset generator for assembly code. It emits `DEFINE()/OFFSET()` constants by compiling C structure layout knowledge into assembler-readable symbols.
- Important symbols/config: `STACK_PT_REGS_OFFSET`, `main()`, extensive `#ifdef CONFIG_*` coverage for PPC32/PPC64, KVM, TM, BookE, PACA, VDSO, cache, RTAS, and tracing-related offsets.
- Dependencies: `linux/kbuild.h` macros, many arch structs (`task_struct`, `thread_struct`, `pt_regs`, `paca_struct`, `kvm_vcpu`, etc.), and feature-specific headers pulled only when relevant configs are enabled.
- Integration role: ABI glue between C and hand-written assembly; any assembly using struct fields, exception frames, or KVM save areas depends on these generated constants staying accurate.
- Risks/study notes: correctness is entirely tied to C struct layout; config skew is the main hazard, so missing/incorrect `#ifdef` coverage can silently break low-level assembly paths.
