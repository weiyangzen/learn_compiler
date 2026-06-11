# Research: sources/bpf-next/drivers/accel/habanalabs/common/mmu/mmu_v2_hr.c

Source group: `group-000981-d5d2b372ef05`
Grouped report: `Docs/researches/groups/group-000981-d5d2b372ef05_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/mmu/mmu_v2_hr.c`
- Purpose: host-resident MMU v2 backend. It stores HOP tables in coherent host memory managed by a `gen_pool`, keyed by physical HOP address in a per-context hash.
- Important symbols: `hl_mmu_v2_hr_init/fini`, `hl_mmu_v2_hr_ctx_init/fini`, `_hl_mmu_v2_hr_map`, `_hl_mmu_v2_hr_unmap`, `hl_mmu_v2_get_last_hop`, `hl_mmu_v2_hr_get_tlb_mapping_params`, `hl_mmu_v2_hr_set_funcs`.
- Dependencies/config: built on the shared HR helpers in `mmu.c` (`hl_mmu_hr_*`), `gen_pool` allocation, and the `hr_funcs` callback table embedded in `struct hl_mmu_funcs`.
- Integration role: enabled only when `prop->pmmu.host_resident` is true. It handles host PMMU, PMMU-huge, and DRAM mappings through one host-resident implementation.
- Risks: `swap_in`/`swap_out` are empty. The code uses `asic_prop.pmmu.hop_table_size` for PTE virtual-address translation and cleanup even when working with DRAM or huge PMMU, so it assumes all HR HOP table sizes match. `hl_mmu_v2_get_last_hop()` depends on `hop_shifts[]` ordering and zero-shift entries being interpreted correctly.
- Study notes: this is the main bridge between the common MMU dispatcher and HR page-table storage. The `hr_funcs` subtable is essential for walking, allocating, and freeing HOP metadata.
