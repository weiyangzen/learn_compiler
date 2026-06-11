# Research: sources/bpf-next/arch/riscv/kernel/cacheinfo.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/cacheinfo.c`
- Purpose: arch-side cache topology helpers for sysfs/cacheinfo, with DT and ACPI population paths plus optional vendor-private attribute groups.
- Important symbols: global `rv_cache_ops`, `riscv_set_cacheinfo_ops()`, `cache_get_priv_group()`, `get_cache_size()`, `get_cache_geometry()`, `populate_cache_leaves()`.
- Dependencies: generic cacheinfo core, `get_cpu_cacheinfo()`, device tree cache nodes, `acpi_get_cache_info()`, `init_of_cache_level()`.
- Integration role: fills `cpu_cacheinfo.info_list` and offers RISC-V-specific private attributes via vendor ops.
- Risks: `get_cacheinfo()` intentionally uses `raw_smp_processor_id()` and assumes homogeneous cache hierarchy per CPU UABI; comments note this is not generally valid for heterogeneous systems.
- Study notes: geometry packs `ways_of_associativity << 16 | coherency_line_size`; ACPI path trusts firmware-reported split levels and asserts bounds with `BUG_ON()`.
