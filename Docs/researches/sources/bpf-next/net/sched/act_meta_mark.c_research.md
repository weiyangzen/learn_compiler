# Research: sources/bpf-next/net/sched/act_meta_mark.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_meta_mark.c`
- Purpose: tiny IFE metadata module for `skb->mark`; `skbmark_encode()`, `skbmark_decode()`, and `skbmark_check()` bridge TC IFE metadata to the skb mark field, with module init/exit registering `ife_skbmark_ops`.
- Important symbols/deps: `tcf_meta_ops ife_skbmark_ops` uses `IFE_META_SKBMARK`, `NLA_U32`, and shared helpers from `<net/tc_act/tc_ife.h>` such as `ife_encode_meta_u32()`, `ife_check_meta_u32()`, `ife_validate_meta_u32()`, and generic alloc/release helpers.
- Risks/study notes: decode does a raw `*(u32 *)data` and ignores `len`, so correctness depends on framework validation; endianness is explicit via `ntohl()`. Compare with the similar `skbprio`/`tcindex` modules to understand which `tcf_meta_ops` hooks are optional vs explicitly supplied.
