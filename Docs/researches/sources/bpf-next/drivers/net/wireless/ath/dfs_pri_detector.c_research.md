# Research: sources/bpf-next/drivers/net/wireless/ath/dfs_pri_detector.c

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/dfs_pri_detector.c`
- Purpose: Low-level PRI sequence detector used by DFS logic. Tracks pulse queues and candidate PRI sequences, using global singleton pools to amortize allocations.
- Important symbols: `global_dfs_pool_stats`, `pde_get_multiple()`, pool helpers, `pseq_handler_create_sequences()`, `pseq_handler_add_to_existing_seqs()`, `pri_detector_add_pulse()`, `pri_detector_init()`.
- Dependencies/config: `dfs_pattern_detector.h` for radar specs/pulses, `dfs_pri_detector.h` for detector structs, spinlocks for global pools.
- Integration role: Implements the actual pulse-to-sequence matching backend instantiated per radar type/per channel by `dfs_pattern_detector.c`.
- Risks: Shared singleton pools are global and spinlock-protected; misuse across lifetimes would leak or double-return elements. Detection heuristics depend on tolerance math and sequence false-count logic; allocation failure clears state and drops detection progress.
- Study notes: Pulses are stored newest-first; stale entries are dropped by windowing. Detection requires both enough matching pulses and not too many falses relative to `num_pri`.
