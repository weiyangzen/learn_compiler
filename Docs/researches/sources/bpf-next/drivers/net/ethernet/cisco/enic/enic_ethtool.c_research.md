# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_ethtool.c

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_ethtool.c`
- Purpose: ethtool support for ENIC covering driver info, stats, queue/ring sizing, coalescing, RX classification queries, RSS key/hash settings, link settings, timestamp capability, and channel counts.
- Important symbols/config: stat descriptor tables (`enic_tx_stats`, `enic_rx_stats`, `enic_gen_stats`, per-RQ/WQ tables), subsystem-device-based media capability mapping in `enic_get_supp_adv_media_type()`, coalescing validation/state via `enic_rx_coal`, and RX classifier dump helpers (`enic_grxclsrlall`, `enic_grxclsrule`).
- Dependencies: uses `enic_dev_fw_info()`/`enic_dev_stats_dump()`, hidden vNIC intr/RSS capability helpers, classifier table state from `enic_clsf.c`, and queue/resource alloc/free helpers from files not shown.
- Integration role: the user-visible management surface for the ENIC driver; many settings feed back into runtime state in `struct enic`, especially coalescing timers, RSS key, and descriptor counts.
- Risks/study notes: `set_ringparam` tears down and reallocates vNIC resources, temporarily closing/reopening the device; supported link modes are derived from PCI subsystem IDs rather than runtime transceiver probing; `get_ts_info` only advertises software TX timestamping.
