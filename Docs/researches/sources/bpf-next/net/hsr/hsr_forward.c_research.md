# Research: sources/bpf-next/net/hsr/hsr_forward.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/hsr/hsr_forward.c`
- Purpose: core frame classification, tagging/stripping, forwarding, local delivery, and PRP/HSR drop policy implementation.
- Important symbols: `is_supervision_frame()`, `hsr_get_untagged_frame()`, `hsr_create_tagged_frame()`, `prp_create_tagged_frame()`, `hsr_drop_frame()`, `hsr_forward_skb()`, `fill_frame_info()`.
- Dependencies/integration: uses protocol ops from `hsr_priv->proto_ops`, node lookup and duplicate registration from `hsr_framereg.c`, and netdevice transmit/delivery paths.
- Risks/study notes: forwarding rules are topology-sensitive and contain special RedBox cases. Frame state is carried in `struct hsr_frame_info`, which may reference one of three skb forms (`std`, `hsr`, `prp`) and creates clones/copies lazily. Duplicate suppression is delegated to `register_frame_out()` via protocol ops.
