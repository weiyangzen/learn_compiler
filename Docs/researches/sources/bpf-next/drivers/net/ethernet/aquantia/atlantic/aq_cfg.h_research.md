# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_cfg.h

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_cfg.h`
- Purpose: central compile-time defaults and tunables for queueing, descriptors, RSS, interrupt moderation, WOL, MTU, and driver metadata.
- Important symbols: descriptor defaults `AQ_CFG_TXDS_DEF`/`AQ_CFG_RXDS_DEF`, frame limits `AQ_CFG_TX_FRAME_MAX`/`AQ_CFG_RX_FRAME_MAX`, RSS table/key sizes, IRQ moderation constants, service/polling timer intervals, and branding strings `AQ_CFG_DRV_*`.
- Dependencies/integration: included through `aq_common.h`, so effectively shared across the driver; ethtool, XDP, queue sizing, and hardware init all rely on these bounds.
- Risks/study notes: `AQ_CFG_RX_FRAME_MAX` is only 2 KiB and is explicitly used by XDP/LRO/MTU checks in `aq_main.c`; `AQ_CFG_FORCE_INTX` and similar knobs are compile-time only.
