# Research: sources/bpf-next/drivers/net/ethernet/intel/libeth/xdp.c

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/xdp.c`
Purpose: common XDP infrastructure on top of `libeth`: XDPSQ sharing/locking, clean-up timers, XDP_TX bulk return/error handling, stash save/restore for partial Rx frames, queue thresholds, and advertised netdev XDP features.

Important symbols/configuration: `libeth_xdpsq_share` static key; lock/timer helpers; `libeth_xdp_tx_exception`; `libeth_xdp_xmit_return_bulk`; `libeth_xdp_load_stash/save_stash`; `libeth_xdp_prog_exception`; `libeth_xdp_return_buff_bulk`; `libeth_xdp_queue_threshold`; `__libeth_xdp_set_features`; module init registering `xdp_ops`.

Dependencies: `net/libeth/xdp.h`, `priv.h`, XDP tracepoints, static keys, delayed work, XSk helper callbacks.

Integration role: optional XDP companion module that plugs buffer-freeing callbacks into `libeth`, provides slow paths and feature-advertising helpers, and supports both driver-owned XDP buffers and `.ndo_xdp_xmit` flows.

Risks: global static-call/static-key state means load/unload ordering matters. Exception paths are correctness-critical because they decide whether bulk state is retried, dropped, or returned to XSk/core. Stash helpers support partial-frame continuation and are easy to misuse.

Study notes: focus on the split between hot-path inline helpers assumed elsewhere and the cold exported helpers here; this file mostly implements the out-of-line slow/control paths.
