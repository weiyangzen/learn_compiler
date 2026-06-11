# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/xsk.c

Source group: `group-002513-6677f7d11ece`
Grouped report: `Docs/researches/groups/group-002513-6677f7d11ece_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/xsk.c`
- Purpose: AF_XDP/XSK data-path glue for `idpf`, covering queue/pool association, XSK RX refill, XSK TX completion/transmit, pool setup, and user-triggered wakeups.
- Important symbols: `idpf_xsk_setup_queue()`/`idpf_xsk_clear_queue()` attach or detach `xsk_buff_pool` objects to RX, RX buffer, TX, and completion queues; `idpf_xskrq_poll()` is the XSK RX NAPI poll loop; `idpf_xsk_xmit()` and `idpf_xsksq_complete()` manage TX ring space, completion, and `xsk_tx_completed()`.
- Configuration/macros: queue feature bits such as `XSK`, `XDP`, `NOIRQ`, `GEN_CHK`, `HSPLIT_EN`; libeth macro generators (`LIBETH_XDP_DEFINE_*`, `LIBETH_XSK_DEFINE_*`) synthesize the XDP/XSK run/finalize/timer helpers around driver callbacks.
- Dependencies: Linux XSK APIs (`xsk_get_pool_from_qid`, `xsk_uses_need_wakeup`, `xsk_set_rx_need_wakeup`), libeth XDP/XSK helpers, `idpf` queue metadata, virtchnl2 split-queue descriptors, and driver XDP TX helpers from `xdp.h`.
- Integration role: only activates when `idpf_xdp_enabled(vport)` is true; maps netdev queue IDs to XSK pools, reconfigures queue behavior for zero-copy, and coordinates pool install/removal with `idpf_qp_switch()` when the netdevice is live.
- Risks/study notes: queue-to-pool mapping for buffer queues is discovered by scanning `vport->dflt_qv_rsrc` and assuming `splitq.rxq_sets[0]`; many setup failures are intentionally silent except pool setup/init paths; TX accounting (`pending`, `xdp_tx`, `next_to_clean/use`) is lock-sensitive and worth tracing alongside the libeth helpers.
