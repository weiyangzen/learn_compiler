# Research: sources/bpf-next/drivers/misc/sgi-gru/grutlbpurge.c

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/grutlbpurge.c`
- Purpose: GRU-side TLB invalidation and MMU notifier integration for keeping GRU translations coherent with Linux MM changes.
- Important symbols/config: TGH selection helpers `get_off_blade_tgh()`/`get_on_blade_tgh()`, `gru_flush_tlb_range()`, `gru_flush_all_tlb()`, MMU notifier callbacks `gru_invalidate_range_start/end`, notifier lifecycle `gru_register_mmu_notifier()`/`gru_drop_mmu_notifier()`, and `gru_tgh_flush_init()`.
- Dependencies: uses `gru_mm_struct.ms_asidmap/ms_asids`, TGH handle accessors from `grutables.h`, UV blade locality helpers, and kernel MMU notifier API.
- Integration role: connects Linux VM invalidation events to GRU hardware invalidates or lazy ASID recycling; also sets per-chiplet TGH allocation policy for local vs remote flushes.
- Risks: invalidate path scans every GRU in the address-space bitmap while holding `ms_asid_lock`; huge pages are explicitly not handled beyond a TODO; local/remote TGH selection assumes current UV topology and finite TGH handle count.
- Study notes: the optimization split is important: active contexts get direct TGH invalidates, inactive ones just have their ASID zeroed so the next load gets a fresh ASID.
