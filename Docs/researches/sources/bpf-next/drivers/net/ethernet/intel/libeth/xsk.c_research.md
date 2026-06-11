# Research: sources/bpf-next/drivers/net/ethernet/intel/libeth/xsk.c

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/xsk.c`
Purpose: AF_XDP/XSk-specific helpers layered on `libeth_xdp`.

Important symbols/configuration: `libeth_xsk_tx_return_bulk`, `libeth_xsktmo_slow`, `libeth_xsk_buff_free_slow`, `libeth_xsk_buff_add_frag`, `__libeth_xsk_run_prog_slow`, `libeth_xsk_prog_exception`, `libeth_xskfq_create/destroy`, `libeth_xsk_init_wakeup`, `libeth_xsk_wakeup`, `libeth_xsk_setup_pool`.

Dependencies: `net/libeth/xsk.h`, `priv.h`, XSk pool APIs, NAPI scheduling/IPI helpers.

Integration role: provides slow-path buffer management, queue refill metadata, wakeup mechanics, and pool DMA mapping for AF_XDP-enabled Intel drivers.

Risks: wakeup scheduling crosses CPUs and relies on correct queue-to-CPU mapping; pool setup must pair map/unmap with the right DMA attrs; XSk exception handling can return `LIBETH_XDP_ABORTED` on ENOBUFS/wakeup configurations, which affects poll control flow.

Study notes: good file to study if tracing how generic XDP support extends to AF_XDP zero-copy queues.
