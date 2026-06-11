# Research: sources/bpf-next/arch/arm/mach-sti/platsmp.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-sti/platsmp.c`
- Purpose: STi SMP bring-up code using firmware-held secondary CPUs that poll a release address.
- Important symbols: `cpu_strt_ptr` is the release mailbox; `sti_boot_secondary()` writes `secondary_startup` physical address there and flushes it; `sti_smp_prepare_cpus()` enables the SCU and maps each CPU node’s `cpu-release-addr`.
- Dependencies/integration: depends on DT CPU nodes, optional `"arm,cortex-a9-scu"`, `memblock_is_memory()` to choose `ioremap()` vs `phys_to_virt()`, and exports `sti_smp_ops`.
- Risks/study notes: `cpu_strt_ptr` is overwritten while iterating possible CPUs, so only the last discovered release address is retained; missing `cpu-release-addr` only logs an error and leaves that CPU unusable.
