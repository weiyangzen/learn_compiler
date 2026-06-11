# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_concat_range_perf.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_concat_range_perf.sh`
Purpose: convenience wrapper that runs only the `performance` subset of `nft_concat_range.sh`, skipping on slow machines. Integration role: exposes the heavy benchmark mode as an extended test. Study note: behavior is entirely driven by `NFT_CONCAT_RANGE_TESTS=performance`.
