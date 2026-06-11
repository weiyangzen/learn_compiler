# Research: sources/bpf-next/include/linux/hmm.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hmm.h`
- Purpose: public HMM page-fault/range-tracking API definitions for devices mirroring or accessing process memory.
- Important symbols: `enum hmm_pfn_flags`, helpers `hmm_pfn_to_page/phys/map_order`, `struct hmm_range`, `hmm_range_fault()`, and timeout constant `HMM_RANGE_DEFAULT_TIMEOUT`.
- Dependencies/integration: depends on MM and `mmu_interval_notifier`; this is the interface device drivers use to snapshot CPU page tables and optionally fault pages in.
- Risks: the bitfield combines input requests and output state in one word, including sticky flags preserved across calls; callers must respect notifier sequencing and lock requirements documented in comments.
- Study notes: understand the PFN word format first: validity, writability, errors, P2P, DMA-mapped stickiness, and map order. `struct hmm_range` shows the minimum state needed to perform and validate a range fault.
