# Research: sources/bpf-next/net/netfilter/nft_last.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_last.c`
Purpose: stateful `"last"` expression that tracks the last jiffies timestamp it observed and reports elapsed milliseconds on dump. Important symbols are heap-allocated `struct nft_last`, `nft_last_eval()`, dump-time wrap handling via `time_before()`, and clone support duplicating snapshot state. Dependencies/integration: no external subsystems beyond nft stateful expression registration and jiffies/msecs conversion. Risks/study notes: runtime eval only updates state; reporting happens through dump, so semantics are control-plane oriented rather than packet-path register output.
