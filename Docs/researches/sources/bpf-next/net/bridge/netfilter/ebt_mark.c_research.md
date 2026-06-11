# Research: sources/bpf-next/net/bridge/netfilter/ebt_mark.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_mark.c`
Purpose: ebtables target for modifying `skb->mark` with set, OR, AND, or XOR operations while also returning an ebtables verdict.

Important symbols/configuration: `ebt_mark_tg()` decodes the high bits of `info->target` as the mark operation and the low verdict bits as the control-flow result; `ebt_mark_tg_check()` validates both the verdict and allowed mark operation.

Dependencies and integration: xtables target `"mark"`; includes 32-bit compat marshal/unmarshal helpers under `CONFIG_NETFILTER_XTABLES_COMPAT`.

Risks: the ABI packs operation and verdict into one field, so validation is essential; misuse can affect downstream policy engines that depend on packet marks outside bridge netfilter.

Study notes: this target is purely metadata mutation; it does not rewrite frame contents.
