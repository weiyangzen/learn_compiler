# Research: sources/bpf-next/arch/arm/mach-axxia/platsmp.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-axxia/platsmp.c`
- Purpose and role: SMP bringup for Axxia using syscon reset release and DT `cpu-release-addr`.
- Key symbols/config: `write_release_addr()`, `axxia_boot_secondary()`, `axxia_smp_prepare_cpus()`, and `CPU_METHOD_OF_DECLARE(... "lsi,syscon-release" ...)`.
- Dependencies, risks, study notes: depends on `secondary_startup`, `phys_to_virt()` access to release slots, and syscon registers `SC_CRIT_WRITE_KEY`/`SC_RST_CPU_HOLD`. There is no explicit `iounmap()` of the mapped syscon region in `axxia_boot_secondary()`, which is worth checking against expected one-shot boot usage.
