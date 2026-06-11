# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/sge.c

Source group: `group-002428-b570d4b0184f`
Grouped report: `Docs/researches/groups/group-002428-b570d4b0184f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/sge.c`
- Purpose: implements the Scatter/Gather Engine DMA path: TX command rings, RX free lists, response queue processing, NAPI/IRQ handling, coalescing, VLAN extraction, per-port statistics, T204 transmit scheduling, and ESPI stuck-packet workarounds.
- Important symbols/configuration: core state structs `cmdQ`, `freelQ`, `respQ`, `sched`, and `sge`; exported lifecycle/control functions `t1_sge_create()`, `t1_sge_configure()`, `t1_sge_start()`, `t1_sge_stop()`, `t1_sge_destroy()`, `t1_vlan_mode()`, `t1_start_xmit()`, `t1_poll()`, `t1_interrupt()`/`t1_interrupt_thread()`; tunable `copybreak`; TX descriptor logic handles oversized page fragments via `compute_large_page_tx_descs()` and `write_large_page_tx_descs()`.
- Dependencies/integration: consumes CPL header layouts from `cpl5_cmd.h`, register macros from `regs.h`, ESPI monitor hooks from `espi.h`, and adapter/port definitions from `common.h`. The netdev layer calls into `t1_start_xmit()` and NAPI, while `cxgb2.c` delegates interrupt, ringparam, and coalescing control here.
- Risks/study notes: correctness depends on careful interaction between locks, generation bits, doorbells, NAPI, and response credits; DMA map failures are not checked; unexpected offload packets are only logged/recycled; the T204 workaround retains and mutates a cached ARP skb for retransmission; `tx_sched_stop()` appears to purge `s->p[s->port].skbq` inside a loop instead of `s->p[i].skbq`, which looks like a visible cleanup bug.
