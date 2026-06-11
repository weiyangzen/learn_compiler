# Research: sources/bpf-next/lib/raid6/algos.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/algos.c`
- RAID6 algorithm registry and runtime selector: lists syndrome-generation and recovery backends, benchmarks generation when enabled, and installs the best available implementation in `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Dependencies include `struct raid6_calls`, `struct raid6_recov_calls`, `raid6_gfmul`, jiffies timing, and optional `CONFIG_RAID6_PQ_BENCHMARK`. Risk: selection order mixes priority checks with benchmarking, so backend priority can short-circuit benchmarking when benchmarking is disabled.
