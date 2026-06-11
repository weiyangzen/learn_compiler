# Research: sources/bpf-next/net/netfilter/nf_conntrack_expect.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_expect.c`
- Purpose: expectation table implementation for conntrack helpers, including hashing, insertion/removal, timeout, clash detection, iteration, and procfs exposure.
- Important symbols/configuration: globals `nf_ct_expect_hash`, `nf_ct_expect_hsize`, `nf_ct_expect_max`; core routines are `nf_ct_expect_alloc/init/put`, `nf_ct_expect_related_report`, `nf_ct_find_expectation`, `nf_ct_remove_expectations`, and timeout handler `nf_ct_expectation_timed_out`; matching/clash logic is in `nf_ct_exp_equal`, `expect_clash`, and `__nf_ct_expect_check`.
- Dependencies/integration/risk/study notes: depends on helper metadata, per-master expectation lists, timer lifecycle, ecache event reporting, and netns-aware hashing. Risks are expectation-table exhaustion, overlap/clash behavior driven by masks, master conntrack lifetime coordination, and permanent expectations bypassing normal unlink flow. Study expectation creation/check/insert as one unit.
