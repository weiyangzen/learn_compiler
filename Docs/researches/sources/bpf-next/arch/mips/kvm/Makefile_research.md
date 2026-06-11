# Research: sources/bpf-next/arch/mips/kvm/Makefile

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/Makefile`
- Purpose: object composition for MIPS KVM build.
- Important symbols/config: includes `virt/kvm/Makefile.kvm`, adds include paths, always builds `mips.o emulate.o entry.o interrupt.o stats.o fpu.o hypcall.o mmu.o vz.o`, conditionally `msa.o` and `loongson_ipi.o`, exports `kvm.o` under `CONFIG_KVM`, and always builds `tlb.o`.
- Dependencies/integration: reveals module boundaries: `tlb.o` lives outside `obj-$(CONFIG_KVM)` because its handlers must exist in host kernel context.
- Risks/study notes: object membership is part of arch bring-up; changing it can alter whether code is built-in vs module-linked and affect low-level exception availability.
