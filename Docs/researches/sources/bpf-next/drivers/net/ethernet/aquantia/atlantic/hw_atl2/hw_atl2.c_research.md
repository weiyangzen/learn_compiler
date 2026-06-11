# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2.c

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2.c`
Purpose/symbols: Main ATL2 hardware-ops implementation; defines capability tables (`hw_atl2_caps_*`), reset/init/QoS/RSS/TC-rate/VLAN/filter/interrupt-moderation logic, and exports `hw_atl2_ops`.
Dependencies/integration: Composes ATL2-specific LLH helpers with reused ATL B0 helpers and firmware ops; it programs queue-to-TC maps, action-resolver entries, RSS tables, and launch-time/interrupt state during device bring-up.
Risks/study notes: Action-resolver programming assumes firmware-provided ART capacity is sufficient but ignores the returned `count`; multicast programming does not visibly clear stale filters beyond the new `count`; many init helpers rely on deferred `aq_hw_err_from_flags()` instead of per-step failure handling.
