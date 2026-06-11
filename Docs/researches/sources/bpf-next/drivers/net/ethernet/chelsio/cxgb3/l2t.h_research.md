# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/l2t.h

Source group: `group-002430-2b840a6f6ff1`
Grouped report: `Docs/researches/groups/group-002430-2b840a6f6ff1_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/l2t.h`
- Purpose: declares the L2T data structures and inline helpers used by offload transmit paths.
- Important symbols: `struct l2t_entry` stores hardware index, address key, VLAN/SMT metadata, neighbour pointer, queued packets, per-entry lock, refcount, and cached destination MAC. `struct l2t_data` is the flexible-array table plus free-count/rover and RCU hook.
- API surface: `t3_l2t_get()`, `t3_l2t_update()`, `t3_l2t_send_slow()`, `t3_init_l2t()`, and `t3_l2e_free()` are the main external entrypoints. `l2t_send()` is the fast inline wrapper that avoids the slow path when the entry is already valid.
- Integration role: `L2DATA(cdev)` retrieves the RCU-protected L2 table from `t3cdev->l2opt`; `set_arp_failure_handler()` and `struct l2t_skb_cb` let higher layers attach per-packet resolution-failure behavior.
- Hardware-specific detail: `W_TCB_L2T_IX` and `V_TCB_L2T_IX()` define the TCB field layout used by redirect/update logic to repoint active connections at a new L2T entry.
- Risks: `L2T_SKB_CB(skb)` overlays `skb->cb`, so any competing user of that control buffer on the same packet would conflict. Refcount helpers assume RCU protection around `L2DATA()` and use `atomic_add_return()`/`atomic_dec_and_test()` semantics that matter for free-count accounting.
- Study notes: use this as the glossary for `l2t.c` and `cxgb3_offload.c::cxgb_redirect()`.
