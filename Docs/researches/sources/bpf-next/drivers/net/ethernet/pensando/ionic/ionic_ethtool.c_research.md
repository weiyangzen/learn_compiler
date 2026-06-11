# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_ethtool.c

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_ethtool.c`
Purpose: large ethtool implementation covering stats, regs dump, link/media reporting, pause/FEC/autoneg configuration, interrupt coalescing, ring/channel reconfiguration, RSS, tunables, module EEPROM reads, timestamp capabilities, and nway reset.

Important symbols/configuration: stats are sourced via `ionic_stats_groups`; `ionic_get_link_ksettings()` decodes transceiver PIDs/PHY types from DMA-updated `port_info`; `ionic_set_coalesce()` translates microseconds to hardware interrupt-coalesce units and toggles DIM flags; `ionic_validate_cmb_config()` and `ionic_cmb_rings_toggle()` control TX/RX push rings in controller memory; `ionic_set_ringparam()` and `ionic_set_channels()` may live-reconfigure queues via `ionic_reconfigure_queues()`; `ionic_get/set_rxfh()` expose RSS table/key; `ionic_get_ts_info()` reflects hardware timestamp capability bits; `ionic_nway_reset()` flaps admin port state.

Dependencies: ethtool core, SFP definitions, port identity/status structs from unseen headers, queue/LIF management from unseen code, stats groups from `ionic_stats.h`, and devcmd helpers.

Integration role: primary user-facing management API for runtime tuning and introspection of an ionic netdevice.

Risks: many setters refuse operation during `FW_RESET`, but otherwise perform live queue or port reconfiguration, so error unwinds matter. `ionic_get_module_eeprom_by_page()` only supports bank 0 and selected pages, and page 1/2/17 paths index with `offset - 128`, so callers must provide offsets consistent with ethtool page semantics. CMB validation compares required pages against BAR length, not against currently available bitmap state.

Study notes: the file is a good map of device capabilities surfaced to userspace. Media support is entirely table-driven from transceiver PIDs visible in `port_info`, not by querying hardware live per request.
