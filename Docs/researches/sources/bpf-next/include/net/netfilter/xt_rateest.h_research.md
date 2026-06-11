# Research: sources/bpf-next/include/net/netfilter/xt_rateest.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/xt_rateest.h`
Defines the shared xtables rate-estimator object with explicit cacheline placement comments to keep `bstats` and `lock` hot for the target path and `rate_est` colder for match-time reads. The main risks are RCU lifetime and refcount handling via `xt_rateest_lookup()` / `xt_rateest_put()`.
