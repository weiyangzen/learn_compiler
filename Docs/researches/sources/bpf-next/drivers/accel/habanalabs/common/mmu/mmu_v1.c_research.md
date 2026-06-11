# Research: sources/bpf-next/drivers/accel/habanalabs/common/mmu/mmu_v1.c

Source group: `group-000981-d5d2b372ef05`
Grouped report: `Docs/researches/groups/group-000981-d5d2b372ef05_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/mmu/mmu_v1.c`
- Purpose: MMU v1 implementation for older ASICs, using device-resident page tables plus a special DRAM default-page mapping scheme.
- Important symbols: `dram_default_mapping_init/fini`, `hl_mmu_v1_map`, `hl_mmu_v1_unmap`, `hl_mmu_v1_get_tlb_info`, `hl_mmu_v1_set_funcs`, and the local `get_hop_pte_addr()`.
- Dependencies/config: relies on DR helpers from `mmu.c` (`hl_mmu_dr_*`), hop constants/macros from `mmu_general.h`, and DRAM defaults from `asic_prop` such as `dram_supports_virtual_memory`, `dram_default_page_mapping`, `mmu_dram_default_page_addr`, and `dram_page_size`.
- Integration role: registered by `hl_mmu_if_set_funcs()` for `ASIC_GOYA`, `ASIC_GAUDI`, and `ASIC_GAUDI_SEC`, providing the `MMU_DR_PGT` backend.
- Risks: `swap_in`/`swap_out` are empty stubs. DRAM paths assume huge-page mappings only. Default DRAM mapping is stateful and preallocates hop tables per context; failures must unwind partially created hops correctly. Context finalization warns but force-frees leaked `pgt_info` entries.
- Study notes: the default DRAM mapping path is the file’s key specialization. Unmap does not simply clear final DRAM PTEs when default-page mapping is enabled; it restores the default zero-page PTE instead.
