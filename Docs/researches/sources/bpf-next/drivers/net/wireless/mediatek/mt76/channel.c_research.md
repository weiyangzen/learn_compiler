# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/channel.c

Source group: `group-002832-798216692101`
Grouped report: `Docs/researches/groups/group-002832-798216692101_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/channel.c`
- Purpose: shared channel-context and remain-on-channel management for mt76, including per-link context assignment, cross-PHY switching, offchannel link allocation, and ROC completion/abort paths.
- Important symbols/config: `mt76_add/remove/change_chanctx`, `mt76_assign/unassign/switch_vif_chanctx`, `mt76_remain_on_channel`, `mt76_abort_roc`, and helper `mt76_get_vif_phy_link`; dynamic `mt76_vif_link` allocation uses `dev->drv->link_data_size`.
- Dependencies/integration/risk/study: integrates mac80211 chanctx/link APIs with mt76 driver callbacks `vif_link_add/remove`, plus scan aborts, delayed work cancellation, and `__mt76_set_channel`. Main risks are lifetime management of dynamically created offchannel links, cross-PHY rebind ordering during `CHANCTX_SWMODE_SWAP_CONTEXTS`, and special monitor-vif handling for zero MAC addresses. Study `mlink->ctx`, `mvif->link[]`, and ROC teardown first.
