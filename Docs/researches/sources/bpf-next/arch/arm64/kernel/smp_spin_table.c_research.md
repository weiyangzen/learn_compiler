# Research: sources/bpf-next/arch/arm64/kernel/smp_spin_table.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/smp_spin_table.c`
Purpose: implements the `"spin-table"` CPU enable method via `struct cpu_operations`. Key symbols are `secondary_holding_pen_release`, `cpu_release_addr[]`, `write_pen_release()`, and the ops trio `smp_spin_table_cpu_init`, `smp_spin_table_cpu_prepare`, `smp_spin_table_cpu_boot`; preparation writes the physical address of `secondary_holding_pen` to the DT-provided `cpu-release-addr`, and boot writes the target CPU’s MPIDR into the holding-pen release flag then issues `sev()`. Dependencies are DT CPU nodes, `of_property_read_u64("cpu-release-addr")`, cache maintenance (`dcache_clean_inval_poc`), MMIO mapping, and the holding-pen entry symbol. Risks are protocol fragility and visibility: endianness is fixed to little-endian by the boot protocol, cache clean/invalidate is required for non-coherent observers, and missing/invalid `cpu-release-addr` blocks CPU bring-up.
