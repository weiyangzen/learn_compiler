# Research: sources/bpf-next/drivers/net/ethernet/intel/igb/igb_xsk.c

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igb/igb_xsk.c`
- Purpose: AF_XDP zero-copy support for `igb`, including XSK pool enable/disable, RX descriptor population from XDP buffers, zero-copy RX NAPI path, XDP execution, and XSK TX submission/wakeup.
- Important symbols/config: `igb_xsk_pool_setup()`, `igb_alloc_rx_buffers_zc()`, `igb_clean_rx_irq_zc()`, `igb_xmit_zc()`, and `igb_xsk_wakeup()` are the main entry points; `igb_realloc_rx_buffer_info()` switches ring bookkeeping between classic and zero-copy layouts.
- Dependencies/integration role: depends on `xsk_buff_pool`, XDP helpers (`bpf_prog_run_xdp`, `xdp_do_redirect`), ring reconfiguration helpers (`igb_configure_{tx,rx}_ring`), and PTP inline RX timestamp extraction via `igb_ptp_rx_pktstamp()`. Enable/disable flows temporarily stop the queue pair NAPI and clean/rebuild rings.
- Risks/study notes: ring mode transitions are invasive and only safe with XDP enabled; RX buffer ownership is subtle because buffers may be passed to SKBs, redirected, transmitted back, or freed; `need_wakeup` handling changes return semantics and backpressure; TX currently sets RS on every descriptor, called out as a performance FIXME.
