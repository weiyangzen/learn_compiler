# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_limit.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_limit.h`
Purpose: original rate-limit match ABI. Important symbols: `XT_LIMIT_SCALE`, `xt_rateinfo` token-bucket fields and `xt_limit_priv *`. Integration role: userspace passes average/burst while kernel fills runtime credit fields; risks/study notes: old ABI exposes internal-looking fields that userspace should not depend on.
