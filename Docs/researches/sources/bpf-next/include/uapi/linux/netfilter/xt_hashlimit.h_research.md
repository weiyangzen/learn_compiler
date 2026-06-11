# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_hashlimit.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_hashlimit.h`
Purpose: hashlimit match/target ABI for rate limiting keyed by flow fields. Important symbols: scaling constants, hash mode bits, `hashlimit_cfg{,1,2,3}`, revisioned `xt_hashlimit_mtinfo*`; depends on `limits.h` and `if.h`. Integration role: configures per-key token buckets and rate comparisons; risks/study notes: revisions change integer widths and add masks/interval, so userspace/kernel revision matching is important.
