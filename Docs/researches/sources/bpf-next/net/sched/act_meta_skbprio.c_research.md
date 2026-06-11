# Research: sources/bpf-next/net/sched/act_meta_skbprio.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_meta_skbprio.c`
- Purpose: IFE metadata adapter for `skb->priority`; it serializes/deserializes the skb priority field and exposes it as metadata name `skbprio`.
- Important symbols/deps: `ife_prio_ops` uses `IFE_META_PRIO`, `NLA_U32`, `skbprio_check()/encode()/decode()`, and shared IFE helpers `ife_get_meta_u32()` / `ife_alloc_meta_u32()`, then registers with `register_ife_op()`.
- Risks/study notes: same raw cast / ignored `len` pattern as the other metadata modules, with `ntohl()` handling byte order. Notably this ops table omits `validate` and `release`, unlike `act_meta_mark.c` and `act_meta_skbtcindex.c`; that is a useful interface detail to confirm in the common IFE layer.
