# Research: sources/bpf-next/net/netfilter/xt_rateest.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_rateest.c`
- Purpose: `rateest` match comparing packet/byte rates from one or two estimator objects.
- Key symbols: `xt_rateest_mt()` reads `gnet_stats_rate_est64`, computes optional deltas, then compares using `LT/GT/EQ`; `xt_rateest_mt_checkentry()` validates mode/flag combinations and resolves named estimators.
- Dependencies/integration: uses external xt_rateest estimator registry (`xt_rateest_lookup/put`) plus generic net stats estimator reads.
- Risks/study notes: supports absolute comparison against constants or relative comparison against a second estimator; name length and estimator existence are enforced at rule load time.
