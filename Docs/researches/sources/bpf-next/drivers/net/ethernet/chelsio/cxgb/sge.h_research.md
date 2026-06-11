# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/sge.h

Source group: `group-002429-712b212ba959`
Grouped report: `Docs/researches/groups/group-002429-712b212ba959_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/sge.h`
- Purpose: public interface for the T1 `sge` block, which appears to own DMA queue setup, RX/TX entry points, interrupt handling, NAPI polling, VLAN feature toggling, per-port stats, and scheduler parameter updates.
- Important symbols: `struct sge_intr_counts` tracks error/pressure conditions like RX drops, response queue overflow, freelist starvation, oversized packets, and per-command-queue fullness/restarts. `struct sge_port_stats` tracks checksum/VLAN/TSO related offload counters.
- API surface: lifecycle (`t1_sge_create/configure/destroy/start/stop`), interrupt path (`t1_interrupt`, `t1_interrupt_thread`, `t1_sge_intr_*`, `t1_sge_intr_error_handler`), data path (`t1_poll`, `t1_start_xmit`), stats readers, and `t1_sched_update_parms`.
- Dependencies: Linux net core types (`sk_buff`, `net_device`, `napi_struct`, `netdev_features_t`), IRQ API, and Chelsio-local `adapter`, `sge_params`, `sge`.
- Integration role: central abstraction boundary between higher driver logic and queue/DMA engine implementation.
- Risks/study notes: no structure definition for `struct sge` here, so ownership/locking rules are opaque; the counters distinguish fatal vs. recoverable cases, which is a useful map for later interrupt-path study.
