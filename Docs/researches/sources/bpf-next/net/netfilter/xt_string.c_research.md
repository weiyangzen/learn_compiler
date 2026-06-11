# Research: sources/bpf-next/net/netfilter/xt_string.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_string.c`
- Purpose: `string` match backed by the kernel textsearch API.
- Key symbols: `string_mt()` calls `skb_find_text()` between configured offsets; `string_mt_check()` validates offsets/algorithm name/pattern length/flags then builds `ts_config` with `textsearch_prepare()`.
- Dependencies/integration: generic textsearch engine, possibly with autoload and ignore-case flags.
- Risks/study notes: check-time validation is strict and stores a kernel-only `config` pointer beyond `usersize`; runtime matching is pure lookup with invert handling.
