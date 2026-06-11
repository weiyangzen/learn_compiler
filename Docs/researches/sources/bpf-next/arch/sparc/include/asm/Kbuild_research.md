# Research: sources/bpf-next/arch/sparc/include/asm/Kbuild

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/Kbuild`
Purpose: declares generated and generic-exported SPARC asm headers. Important symbols/config: generated syscall tables for 32/64-bit, generic reuse of `agp.h`, `kvm_para.h`, `mcs_spinlock.h`, `text-patching.h`. Dependencies: header generation pipeline. Integration role: controls installed header set under `include/generated` and `asm/`. Risks/study notes: syscall table generation is part of ABI surface.
