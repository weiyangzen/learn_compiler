# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_link.c

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_link.c`
- Purpose: ethtool/link-settings translation layer. It converts firmware PHY/link state into kernel link modes and converts user ethtool requests back into HWRM PHY configuration.
- Important symbols: media/speed mapping tables (`bnge_phy_types`, `bnge_link_modes`, `bnge_*_speeds2_masks`), state helpers `bnge_init_ethtool_link_settings()`, `bnge_probe_phy()`, `bnge_update_phy_setting()`, `bnge_get_link_ksettings()`, `bnge_set_link_ksettings()`, and event handler `bnge_link_async_event_process()`.
- Dependencies/integration: consumes `bnge_link_info` from `bnge_link.h`, HWRM operations from `bnge_hwrm_lib.h`, and ethtool/linkmode APIs. `bnge_netdev.c` uses it during open, close, service-work retries, and async event handling.
- Risks/study notes: supported speeds are only the high-speed optical/DAC families visible here; unmapped speed/media/signal combinations intentionally fall back to “unknown.” The link-mode table uses zero as an “unknown” sentinel, relying on the comment that bit 0 is not a valid supported mode here. Forced speed logic is strict about lanes and full duplex.
