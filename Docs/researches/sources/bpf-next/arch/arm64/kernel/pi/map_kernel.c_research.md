# Research: sources/bpf-next/arch/arm64/kernel/pi/map_kernel.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/pi/map_kernel.c`
Purpose: early PI-stage creation of the final kernel virtual mapping, including KASLR relocation, optional dynamic SCS patching, BTI/PAC-dependent text permissions, LPA2 idmap transition, FDT temporary mapping, and feature-override parsing. Important symbols are `map_kernel()`, `remap_idmap_for_lpa2()`, `map_fdt()`, `ng_mappings_allowed()`, and entrypoint `early_map_kernel()`. Dependencies include page-table constructors from `map_range.c`, relocation and SCS patch helpers, CPU feature probes, TCR/TTBR updates, and many linker section boundaries. Integration role: this is the central early-boot MMU mapping builder that turns the PI environment into the normal kernel VA layout. Risks are high: multi-pass remapping, transient TTBR replacement, LPA2 descriptor reinterpretation hazards, and subtle policy interactions between KASLR, KPTI NG mappings, BTI, PAC, and `rodata=off`. Study notes: read the mapping/protection policy in `map_kernel()` before the LPA2 and FDT helpers.
