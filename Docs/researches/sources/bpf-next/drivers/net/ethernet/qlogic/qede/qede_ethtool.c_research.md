# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_ethtool.c

Source group: `group-002623-6baf08a4e173`
Grouped report: `Docs/researches/groups/group-002623-6baf08a4e173_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_ethtool.c`
- Implements the driver’s ethtool surface for both PFs and VFs: stats/strings, link settings, coalescing, ring/channel sizing, pause/EEE/FEC, module EEPROM, self-tests, RSS, Rx classification, firmware flash/dumps, and feature-specific VF restrictions.
- The statistics path is table-driven. `qede_rqstats_arr`, `qede_tqstats_arr`, and `qede_stats_arr` map offsets to exported names; `qede_is_irrelevant_stat()` filters PF-only or chip-family-specific counters so VF/BB/AH instances expose the right subset. `qede_get_ethtool_stats()` synchronizes by-demand stats collection with `__qede_lock()` and `stats_lock`.
- Link configuration is delegated to `edev->ops->common`, but this file performs policy/validation: `qede_set_link_ksettings()` validates autoneg and forced-speed requests against `qede_forced_speed_maps`; `qede_set_pauseparam()`, `qede_set_eee()`, and `qede_set_fecparam()` translate ethtool structures into `qed_link_params` override flags.
- Runtime topology controls are reload-driven. `qede_set_ringparam()`, `qede_set_channels()`, `qede_change_mtu()`, XDP changes, and some feature toggles call `qede_reload()` so queue layout and firmware state are rebuilt consistently. Channel changes must stay divisible by `num_hwfns`.
- RSS support is split between `qede_filter.c` helpers and ethtool handlers here. `qede_get_rxfh*` exposes the cached key/indirection state; `qede_set_rxfh()` and `qede_set_rxfh_fields()` update local state and push it live with `ops->vport_update()` when the device is open.
- Self-test code is notable because it manually touches datapath structures. `qede_selftest_run_loopback()` disables NAPI/interrupts, forces loopback link mode, crafts a test frame, pushes it through raw Tx BDs/doorbells, polls for completion, and then validates the received frame contents from the Rx completion/ring state.
- PF/VF split is explicit at the bottom: `qede_ethtool_ops` exposes the full surface, while `qede_vf_ethtool_ops` omits unsupported PF-only operations such as firmware flash, register dumps, module EEPROM, WoL, pause, FEC, and self-tests.
- Risks and study notes: several operations are stateful and concurrency-sensitive (`dump_info` accumulates args across `set_dump()` calls, self-tests temporarily reprogram link state, channel/ring changes trigger reloads); module EEPROM reads intentionally tolerate A2-read failure and may return partial data; and any work in this file usually needs a second pass through `qede.h` and the lower `qed` ops definitions.
