# Research: sources/bpf-next/net/smc/smc_stats.c

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_stats.c`
- Purpose: allocates per-net statistics state and exposes aggregated SMC stats over generic netlink.
- Important symbols/dependencies: `smc_stats_init()/exit()`, `smc_nl_get_stats()`, `smc_nl_get_fback_stats()`, and the nested-attribute builders `smc_nl_fill_stats_*()`. It depends on `net->smc.smc_stats`, `net->smc.fback_rsn`, `smc_gen_nl_family`, and the dump context in `smc_netlink.h`.
- Integration/risk/study notes: stats aggregation sums the whole `struct smc_stats` as a `u64` array, so layout assumptions matter. Dump functions often return `skb->len` even on partial/error paths, which matches netlink dump style but makes failures appear as truncated output rather than explicit errno to callers.
