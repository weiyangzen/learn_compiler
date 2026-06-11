# Research: sources/bpf-next/net/xfrm/xfrm_iptfs.c

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_iptfs.c`
- Purpose: implements IP-TFS/AGGFRAG tunnel mode for XFRM, including ingress aggregation/fragmentation, egress reorder/reassembly, timers, state cloning, and user-configurable SA parameters.
- Important symbols: `struct xfrm_iptfs_data` and `xfrm_iptfs_config`; alloc/frag-sharing helpers (`iptfs_alloc_skb`, frag-walk helpers); receive path `iptfs_input`, `iptfs_input_ordered`, `iptfs_reassem_cont`, reorder helpers and `iptfs_drop_timer`; send path `iptfs_output_collect`, `iptfs_output_queued`, `iptfs_first_skb`, `iptfs_copy_create_frags`, `iptfs_delay_timer`; state ops via `iptfs_mode_cbs`.
- Dependencies: depends on ESP/XFRM mode callbacks, hrtimers, GRO, tracepoints from `trace_iptfs.h`, skb sequencing helpers, and crypto AEAD block/authsize data for MTU calculation.
- Integration role: registers as `XFRM_MODE_IPTFS`, overriding output collection and input processing beyond standard tunnel mode; it modifies `x->props.header_len`/`enc_hdr_len` and carries SA-specific queue/reorder state in `x->mode_data`.
- Risks: highest-complexity file in this subset. It mixes timers, queue accounting, reorder windows, fragment sharing versus copying, partial reassembly state, and recursive reinjection through `xfrm_input(..., -2)`. Mismanaging sequence ordering or SKB ownership would be catastrophic.
- Study notes: separate mental models help: outbound side is “queue, maybe fragment, aggregate, timer flush”; inbound side is “reorder by ESP seq, reconstruct inner packets, reinject”. The tracepoints are essential for understanding behavior.
