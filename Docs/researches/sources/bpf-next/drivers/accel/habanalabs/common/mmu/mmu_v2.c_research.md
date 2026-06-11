# Research: sources/bpf-next/drivers/accel/habanalabs/common/mmu/mmu_v2.c

Source group: `group-000981-d5d2b372ef05`
Grouped report: `Docs/researches/groups/group-000981-d5d2b372ef05_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/mmu/mmu_v2.c`
- Purpose: MMU v2 device-resident backend for newer ASICs, with six-hop architecture support and address scrambling in the DRAM/HMMU path.
- Important symbols: `hl_mmu_v2_map`, `hl_mmu_v2_unmap`, `hl_mmu_v2_get_tlb_info`, `hl_mmu_v2_set_funcs`.
- Dependencies/config: uses `MMU_ARCH_6_HOPS`, `asic_funcs->{scramble_addr,descramble_addr,read_pte}`, `asic_prop.dmmu`, and common DR helpers like `hl_mmu_dr_get_alloc_next_hop_addr()` and `hl_mmu_dr_put_pte()`.
- Integration role: selected for `MMU_DR_PGT` on `ASIC_GAUDI2*` devices. It is the device-resident half of the v2 split; host mappings are expected to use `mmu_v2_hr.c`.
- Risks: explicitly rejects non-DRAM addresses, so misrouting host mappings into this backend is a hard failure. `swap_in`/`swap_out` are empty. Error unwinds free only newly allocated hops, so correctness depends on `hop_new[]` bookkeeping.
- Study notes: this file is simpler than v1 because it has no default DRAM zero-page machinery; the main architecture-specific detail is scrambling and variable “last hop” detection through `last_mask`.
