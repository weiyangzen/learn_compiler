# Research: sources/bpf-next/net/bridge/br_cfm.c

Source group: `group-004037-9cd33206c466`
Grouped report: `Docs/researches/groups/group-004037-9cd33206c466_research.md`

## `sources/bpf-next/net/bridge/br_cfm.c`
- Purpose: Connectivity Fault Management implementation for bridge ports, including MEP/peer-MEP lifecycle, CCM transmit/receive handling, defect detection, and bridge notifications.
- Important symbols: `br_cfm_mep` and `br_cfm_peer_mep` are managed in per-bridge hlist structures. Helpers `interval_to_us`, `interval_to_pdu`, `pdu_to_interval` normalize user configuration and wire encoding.
- CCM transmit path: `ccm_frame_build()` assembles Ethernet+CFM+CCM frames with optional status TLVs; `ccm_tx_work_expired()` periodically sends CCMs until the configured duration ends.
- CCM receive/defect path: `br_cfm_frame_rx()` parses inbound CFM frames for the bridge frame handler, checks MD level/version/opcode/MAID/peer MEP/interval, updates sequence/RDI/TLV status, and restarts peer timers. `ccm_rx_work_expired()` declares defects after 3.25 missed intervals.
- Management API: create/delete/configure MEPs, configure continuity check, add/remove peer MEPs, set RDI, start/stop periodic CCM transmit, count objects, and destroy per-port state on port deletion.
- Integration role: installs a frame handler for `ETH_P_CFM` only when at least one MEP exists, and notifies bridge userspace via `br_info_notify(... RTEXT_FILTER_CFM_STATUS)`.
- Risks/study notes: timers and delayed work are core to semantics; enable/disable transitions reset status and sequence counters. The implementation currently rejects VLAN-domain and Up-MEP configurations explicitly.
