# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_tx.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_tx.c`
- Purpose: DPMAIF TX datapath implementation. It queues SKBs, maps payloads for DMA, builds DRB rings, pushes descriptor counts to hardware, and reclaims completed TX buffers from IRQ/workqueue context.
- Important symbols: `DPMAIF_DRB_LIST_LEN` fixed ring size; descriptor helpers `t7xx_setup_msg_drb()`, `t7xx_setup_payload_drb()`, `t7xx_record_drb_skb()`; producer path `t7xx_dpmaif_tx_send_skb()` -> TX thread -> `t7xx_do_tx_hw_push()` -> `t7xx_dpmaif_add_skb_to_ring()`; completion path `t7xx_dpmaif_irq_tx_done()` -> `t7xx_dpmaif_tx_done()` -> `t7xx_dpmaif_tx_release()`.
- Dependencies/integration: Uses DPMAIF HW helpers from `t7xx_dpmaif.h`/`t7xx_hif_dpmaif.h`, PCI PM/sleep gating from `t7xx_pci.h`, runtime PM, workqueues, and net/core SKB APIs. `callbacks->state_notify()` connects back into `t7xx_netdev.c` for queue wake/stop.
- Risks: Concurrency is nontrivial: ring indices are touched from TX thread, IRQ work, and stop/clear paths; correctness depends on spinlocks plus atomics (`tx_budget`, `tx_processing`). `t7xx_dpmaif_tx_stop()` busy-waits without sleep, and the unmap rollback path restores `drb_wr_idx` without the same locking discipline used on the fast path.
- Study notes: Read as three loops: enqueue to `tx_skb_head`, burst-drain into DRBs, then release on UL done IRQ. The message DRB precedes payload DRBs for each packet.
