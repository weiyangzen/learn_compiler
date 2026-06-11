# Research: sources/bpf-next/net/netfilter/nft_counter.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_counter.c`
Purpose: provide per-CPU packet/byte counters as expression and object, with optional dump-time reset and flow-offload stats ingestion. Important symbols are per-CPU `struct nft_counter`, global per-CPU `nft_counter_sync`, serialized reset via `nft_counter_lock`, and `nft_counter_offload_stats()`. Dependencies/integration: uses `u64_stats_sync` for lockless reads, nft offload hooks, and external init via `nft_counter_init_seqcount()`. Risks/study notes: reset only adjusts the current CPU copy after summing all CPUs, so understanding the intended synchronization model is important; clone snapshots totals into one CPU bucket, which changes distribution but preserves visible totals.
