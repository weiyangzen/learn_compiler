# Research: sources/bpf-next/arch/powerpc/mm/book3s32/mmu.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s32/mmu.c`
Owns 32-bit Book3S MMU bring-up and BAT/hash-table policy. Important state includes `early_hash`, `Hash/Hash_size/Hash_mask/_SDR1`, global `BATS`, `bat_addrs`, and `mmu_hash_lock`; key functions cover BAT discovery (`find_free_bat`), BAT sizing/mapping (`bat_block_size`, `setbat`, `setibat`, `mmu_mapin_ram`), permission tightening (`mmu_mark_initmem_nx`, `mmu_mark_rodata_ro`), fault-time preload (`hash_preload`, `__update_mmu_cache`), and HPT allocation/patching (`MMU_init_hw`, `MMU_init_hw_patch`). It integrates directly with the assembly patch sites from `hash_low.S`, with memblock allocation, and with strict RWX/debug-pagealloc policy; notable risk is that BAT sizing/alignment and split RX/RW mapping decisions are architecture-constrained and easy to regress.
