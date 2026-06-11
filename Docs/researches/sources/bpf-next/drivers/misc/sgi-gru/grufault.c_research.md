# Research: sources/bpf-next/drivers/misc/sgi-gru/grufault.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/grufault.c`
- Purpose: handles GRU-detected TLB misses both from interrupt context (FMM) and user polling/context calls (UPM), including virtual-to-physical translation and TLB drop-in.
- Important symbols: `gru_find_vma()`, `gru_find_lock_gts()`, `gru_vtop()`, `gru_try_dropin()`, interrupt handlers `gru0_intr/gru1_intr/gru_intr_mblade`, user entry points `gru_handle_user_call_os`, `gru_get_exception_detail`, `gru_user_unload_context`, `gru_user_flush_tlb`, `gru_set_context_option`.
- Dependencies: GRU state/thread tables from unseen headers, `gruhandles.h` TFH/CBE helpers, Linux MM/GUP/PTE walkers, UV GPA translation, wait queues and mmap locks.
- Integration role: this is the hard part of GRU virtualization: it resolves GRU TLB faults back into Linux mappings and restarts hardware instructions.
- Risks: atomic fault handling can fall back to user-polling mode when locks or page state prevent safe resolution. Correctness depends on GRU hardware race-elimination between invalidates and drop-ins, which the code documents but cannot enforce. Direct page-table walk in `atomic_pte_lookup()` is arch- and hugepage-sensitive.
- Study notes: follow `gru_try_dropin()` carefully; it is the central state machine with distinct fail paths (`no_asid`, `upm`, `invalid`, `range_active`). `gru_preload_tlb()` optimizes BCOPY only.
