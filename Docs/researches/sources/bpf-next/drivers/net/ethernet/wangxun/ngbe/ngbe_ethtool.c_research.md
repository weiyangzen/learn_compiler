# Research: sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_ethtool.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_ethtool.c`
- NGBE-specific ethtool bindings layered on common `wx_ethtool` helpers, mainly customizing ring-size reconfiguration.
- Key logic: `ngbe_set_ringparam` clamps/aligned descriptor counts, handles running vs stopped device, allocates temp rings, then tears down and rebuilds queues via `ngbe_down`, `wx_set_ring`, `wx_configure`, `ngbe_up`.
- Depends on generic ethtool callbacks from `wx_ethtool.h`, common ring helpers, and NGBE lifecycle functions in `ngbe_main.c`.
- Risks/study notes: live ring resize is reset-heavy and assumes `wx_set_ring` plus `wx_configure` can rebuild state cleanly; no chip-specific validation beyond generic limits.
