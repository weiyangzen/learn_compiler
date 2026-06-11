# Research: sources/bpf-next/drivers/net/ethernet/sfc/ethtool_common.c

Source group: `group-002638-db78b025c8aa`
Grouped report: `Docs/researches/groups/group-002638-db78b025c8aa_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ethtool_common.c`
Purpose: common ethtool support for newer `sfc` NICs, covering driver info, stats, self-tests, pause/FEC/link settings, RX classification filters, RSS configuration/contexts, reset, and module EEPROM/info access.

Important symbols/configuration:
- `struct efx_sw_stat_desc` and `efx_sw_stat_desc[]`: declarative table mapping software stats to `efx_nic`, `efx_channel`, or `efx_tx_queue` fields via offsets plus reader callbacks.
- `efx_ethtool_fill_self_tests()`, `efx_fill_test()`, `efx_fill_loopback_test()`: keep self-test string layout and result layout consistent.
- `efx_describe_per_queue_stats()`: adds per-channel TX/RX packet counters plus XDP TX queue packet counters.
- RX flow classification helpers:
  - `efx_ethtool_get_class_rule()`: converts internal `efx_filter_spec` to ethtool flow specs.
  - `efx_ethtool_set_class_rule()`: validates ethtool flow specs and converts them back to internal filter specs.
- RSS support:
  - `efx_ethtool_get_rxfh_fields()`: reports hash tuple fields per flow type and RSS context.
  - `efx_ethtool_get_rxfh()`, `efx_ethtool_set_rxfh()`: default RSS key/indir handling.
  - `efx_ethtool_create_rxfh_context()`, `modify`, `remove`: custom RSS context lifecycle via type hooks.
- Locking-sensitive entry points use `efx->mac_lock` or `efx->stats_lock`; some comments require `rtnl_lock`.

Dependencies:
- Core driver types/macros from `net_driver.h`, `nic.h`, `rx_common.h`.
- Firmware/PHY/MCDI plumbing via `mcdi.h`, `mcdi_port_common.h`.
- Self-test implementation via `selftest.h`.
- Many operations defer to NIC-type methods or MCDI helpers: `describe_stats`, `update_stats`, `rx_push_rss_config`, `rx_push_rss_context_config`, `map_reset_flags`, `efx_mcdi_phy_*`, `efx_mcdi_port_reconfigure()`.

Integration role:
- This is the shared ethtool implementation layer for non-Falcon `sfc` devices.
- It bridges user-visible ethtool ABI to internal driver state, firmware-backed link/FEC/module operations, filter tables, and RSS context management.
- It also aggregates HW stats, SW stats, per-queue counters, and PTP stats into one ethtool stats surface.

Risks:
- Offset-based stat extraction assumes field layout/types stay aligned with descriptor macros; silent breakage is possible if structures evolve incorrectly.
- `efx_ethtool_fill_self_tests()` dereferences `tests` even though some callers pass `NULL`; in this partial view that only works if callers always provide storage for actual use, so this is a study point to verify elsewhere.
- RX filter conversion code only accepts exact full/empty masks for most fields; partial masks are rejected by design and unsupported cases fall into `WARN_ON(1)`.
- Stats collection mixes locked and unlocked phases: software stats are under `stats_lock`, per-queue packet counters and XDP counters are collected after unlocking.

Study notes:
- Compare this file with Falcon’s `falcon/ethtool.c` to see the evolution from PHY-op based control to MCDI-based control and from simple RSS to multi-context RSS.
- Follow `efx_filter_spec` definitions and NIC-type `rx_push_*` hooks to understand what filter/RSS capabilities the hardware actually exposes.
- The ethtool-facing ABI surface here is large; it is a good anchor for learning which driver subsystems are considered user-configurable.
