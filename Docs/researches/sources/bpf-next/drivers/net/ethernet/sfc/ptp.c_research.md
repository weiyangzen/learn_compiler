# Research: sources/bpf-next/drivers/net/ethernet/sfc/ptp.c

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ptp.c`
- Purpose: full PTP implementation for timestamping, PHC exposure, packet/event matching, synchronization between host and MC clocks, PTP filter management, and PTP-specific channel behavior.
- Important symbols/configuration: `struct efx_ptp_data` is the main state object; time-format conversion pairs (`efx_ptp_ns_to_s27`/`efx_ptp_s27_to_ktime_correction`, `efx_ptp_ns_to_s_qns`/`efx_ptp_s_qns_to_ktime_correction`) encode hardware timestamp ABI; `efx_ptp_enable/disable/synchronize()`, `efx_ptp_tx()`, `efx_ptp_rx()`, and `efx_time_sync_event()` are core integration points.
- Dependencies/integration/risk/study: depends on MCDI PTP opcodes, RX/TX queueing, filter insertion/removal helpers, Linux PTP clock APIs, and sync-event fields carried on event queues. Risks are high: multi-stage async state machines, event fragmentation rules, time-window validation heuristics, and dual transport paths (MC-transmit vs MAC TX timestamps). Study this file as a separate subsystem with its own queues, workqueues, and firmware protocol.
