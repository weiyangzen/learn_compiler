# Research: sources/bpf-next/drivers/misc/sgi-gru/grufile.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/grufile.c`
- Purpose: module init/exit, misc device/file ops, VMA setup/teardown, context-creation ioctl path, GRU discovery, table allocation, and interrupt setup.
- Important symbols: global GRU topology state (`gru_base`, `gru_start_paddr`, `gru_max_gids`), `gru_file_mmap()`, `gru_vma_close()`, ioctl dispatcher `gru_file_unlocked_ioctl()`, `gru_init_tables()`, `gru_setup_tlb_irqs()`, `gru_init()/gru_exit()`, `gru_vm_ops`.
- Dependencies: UV platform detection/MMRs/IRQ APIs, miscdevice/procfs, unseen helpers for context allocation/unload/proc/kernel services.
- Integration role: subsystem root for userspace access (`/dev/gru`) and hardware bring-up across all GRU chiplets in the machine.
- Risks: strongly platform-specific (`is_uv_system()` and hub revision check). Resource accounting derives `max_user_cbrs/max_user_dsr_bytes` from the minimum across detected chiplets, so topology matters. IRQ setup has a fairly manual unwind path.
- Study notes: use this file for lifecycle: detect platform -> register misc device/proc -> build per-blade/per-chiplet tables -> install TLB IRQs.
