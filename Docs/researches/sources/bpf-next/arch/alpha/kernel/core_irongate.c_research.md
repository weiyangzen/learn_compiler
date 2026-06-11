# Research: sources/bpf-next/arch/alpha/kernel/core_irongate.c

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/kernel/core_irongate.c`
- Purpose: supports IRONGATE/AMD761 systems with PCI config ops, error clearing, special Albacore memory reservation, AGP setup disablement, and AGP-aware `ioremap/iounmap`.
- Dependencies/integration/risk/study notes: depends on IRONGATE register blocks, initrd relocation, memblock, AGP/GATT state, and Alpha remap helpers. Key risks are chipset-version branching, direct GATT walking in `irongate_ioremap()`, and explicit comments that AGPGART coherency is unresolved.
