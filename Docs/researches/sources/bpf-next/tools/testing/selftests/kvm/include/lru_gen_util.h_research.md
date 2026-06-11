# Research: sources/bpf-next/tools/testing/selftests/kvm/include/lru_gen_util.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/lru_gen_util.h`
- Purpose: declarations and data structures for reading/parsing `lru_gen` debugfs/memcg statistics (`generation_stats`, `node_stats`, `memcg_stats`) and driving aging/find-generation helpers.
- Dependencies/integration: uses fixed limits (`MAX_NR_GENS`, `MAX_NR_NODES`) and named sysfs/debugfs paths so tests can reason about kernel LRU generation behavior. Risk/study: the hardcoded maxima intentionally bound parser shape; larger kernel outputs would need code changes, not just runtime config.
