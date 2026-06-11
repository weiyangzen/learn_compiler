# Research: sources/bpf-next/drivers/net/ethernet/google/gve/gve_dqo.h

Source group: `group-002460-e8b2f7e59255`
Grouped report: `Docs/researches/groups/group-002460-e8b2f7e59255_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_dqo.h`
- Purpose: DQO-mode public interface and small inline helpers for doorbells and interrupt moderation.
- Important symbols: function declarations for DQO TX/RX/XDP ring lifecycle and poll routines; `gve_tx_put_doorbell_dqo`, `gve_setup_itr_interval_dqo`, `gve_write_irq_doorbell_dqo`, `gve_set_itr_coalesce_usecs_dqo`.
- Configuration/constants: ITR enable/mask bits, `GVE_TX_IRQ_RATELIMIT_US_DQO`, `GVE_RX_IRQ_RATELIMIT_US_DQO`, `GVE_MAX_ITR_INTERVAL_DQO`, and completion timeout constants for reinjection/deallocation.
- Integration role: included by `gve_main.c` and `gve_ethtool.c`; the ethtool coalesce path writes DQO IRQ doorbells through these helpers, and main NAPI path selects DQO pollers through these declarations.
- Risks/study notes: `gve_setup_itr_interval_dqo` silently truncates to 2us granularity and masks to 12 bits; doorbell indices are device-provided big-endian fields, so incorrect conversion would hit the wrong MMIO slot.
