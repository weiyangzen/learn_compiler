# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_ptp.c

Source group: `group-002510-8e70944d26b0`
Grouped report: `Docs/researches/groups/group-002510-8e70944d26b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_ptp.c`
- Purpose: PTP/PHC implementation for IDPF, including capability interpretation, device/system time reads, cross-timestamps, time/frequency adjustment, cached-PHC maintenance, timestamp extension, and per-vport Tx/Rx timestamp mode control.
- Important symbols: `idpf_ptp_get_features_access` derives direct vs mailbox access per feature; `idpf_ptp_read_src_clk_reg*` and `idpf_ptp_get_sync_device_time*` implement clock reads/crosstimestamps; `idpf_ptp_settime64`/`adjtime`/`adjfine` program the clock; `idpf_ptp_update_cached_phctime` refreshes the cached 64-bit PHC basis used by `idpf_ptp_extend_ts`; `idpf_ptp_request_ts` manages Tx timestamp latch allocation.
- Dependencies/integration: relies on `adapter->ptp` state from capability negotiation, device `reg_ops.ptp_reg_init`, PTP kernel APIs (`ptp_clock_register`, worker scheduling, cross-timestamp helpers), mailbox-backed PTP commands, and per-vport queue structures for Rx/Tx timestamp enablement.
- Risks/study notes: `idpf_ptp_adjfine` logs mailbox errors but still returns `0`, so callers cannot detect failure; the `set_dev_clk_time_access` mailbox capability assignment uses the same capability constant as direct access in visible code, which looks suspicious; timestamp extension intentionally discards values if cached PHC time is older than 2 seconds.
