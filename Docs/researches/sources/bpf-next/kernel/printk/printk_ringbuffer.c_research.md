# Research: sources/bpf-next/kernel/printk/printk_ringbuffer.c

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/printk/printk_ringbuffer.c`
Purpose: lockless printk record store built from two coupled rings: a descriptor ring (`prb_desc_ring`) for metadata/state and a text-data ring (`prb_data_ring`) for payload blocks.

Important symbols/configuration: `desc_reserve()`, `data_alloc()`, `prb_reserve()`, `prb_commit()`, `prb_final_commit()`, `prb_read_valid()`, `prb_first_seq()`, `prb_next_seq()`, and `prb_init()` are the main lifecycle API. Descriptor states are `reserved`, `committed`, `finalized`, `reusable`, plus pseudo-state `miss`. Macros like `DESC_SV()`, `DESC_ID()`, `DATA_INDEX()`, `FAILED_LPOS`, and `EMPTY_LINE_LPOS` encode IDs and special logical positions.

Dependencies: relies on `printk_ringbuffer.h` types/macros, Linux atomics, IRQ save/restore, SMP memory barriers, and internal printk helpers such as `panic_on_this_cpu()`, `debug_non_panic_cpus`, and `legacy_allow_panic_sync`.

Integration role: this is the core implementation behind printk’s in-kernel record buffering. Writers reserve/commit records with IRQs disabled across the critical reserve/commit window; readers do non-blocking sequence-based traversal over finalized records.

Risks: correctness is barrier-heavy and ABA-sensitive, especially on 32-bit wraparound paths. Data/descriptor recycling is intentionally racy but validated through back-pointers and queried states; small mistakes here would produce silent log corruption or reader stalls. `prb_reserve_in_last()` is subtle because it reopens only the newest committed record and depends on caller identity plus head stability.

Study notes: the file is structured around descriptor lifecycle, text-block lifecycle, then public writer/reader APIs. The large docblock and `LMM(function:letter)` labels are essential for understanding the intended memory-order proofs; follow `desc_read()`, `desc_reserve()`, `data_push_tail()`, and `_prb_commit()` first.
