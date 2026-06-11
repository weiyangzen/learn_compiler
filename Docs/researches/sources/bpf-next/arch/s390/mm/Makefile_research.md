# Research: sources/bpf-next/arch/s390/mm/Makefile

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/mm/Makefile`
- Purpose: build manifest for the s390 MM subsystem.
- Important configuration: always builds core MM objects (`init.o`, `fault.o`, `mmap.o`, `vmem.o`, `pgtable.o`, etc.); conditionally adds CMM, debug virtual address helpers, hugepage support, pagetable dump, pfault support, and `gmap_helpers.o` whenever KVM is built.
- Dependencies: Kconfig switches such as `CONFIG_CMM`, `CONFIG_DEBUG_VIRTUAL`, `CONFIG_HUGETLB_PAGE`, `CONFIG_PTDUMP`, `CONFIG_PFAULT`, and `CONFIG_KVM`.
- Integration role: shows that gmap helper code is treated as MM support rather than KVM-local support, which matters when tracing dependencies of nested virtualization and guest mapping code.
- Risks: none beyond standard build gating.
- Study notes: the `obj-$(subst m,y,$(CONFIG_KVM))` pattern forces `gmap_helpers.o` in for built-in or modular KVM.
