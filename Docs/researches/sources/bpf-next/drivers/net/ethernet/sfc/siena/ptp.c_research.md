# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/ptp.c

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/ptp.c`
- Purpose: full Precision Time Protocol implementation for Siena-class devices, covering MC-assisted timestamping, PHC registration, PTP packet classification, RX event matching, time synchronization, PPS handling, and optional MAC TX timestamp integration.
- Important symbols/configuration: `struct efx_ptp_data`, `efx_ptp_get_attributes()`, `efx_ptp_get_timestamp_corrections()`, `efx_ptp_enable()/disable()`, `efx_ptp_synchronize()`, `efx_siena_ptp_tx()`, `efx_siena_ptp_event()`, `efx_siena_time_sync_event()`, `__efx_siena_rx_skb_attach_timestamp()`, PHC ops `efx_phc_*`, and `efx_ptp_channel_type`.
- Dependencies: MCDI PTP commands, workqueues, `ptp_clock_kernel`, PPS helpers, filter insertion/removal, TX queue APIs, and `sync_events_state` fields on `struct efx_channel`.
- Integration role: owns the dedicated PTP extra channel when available, exposes ethtool/net_tstamp configuration, sends/receives timestamped traffic, and converts NIC time formats (seconds+nsecs, s27, quarter-nsecs) into kernel time.
- Risks: RX event queue is small (`MAX_RECEIVE_EVENTS = 8`) and unmatched packets/events expire after 10 ms; fragmented PTP MCDI events must arrive in strict sequence; synchronization quality depends on host timing windows and can be invalidated by host time adjustments; older firmware paths fall back to default formats/corrections; inline RX timestamping is only attached when sync events are in `SYNC_EVENTS_VALID`.
- Study notes: trace the control flow through `efx_ptp_probe()`, `efx_siena_ptp_change_mode()`, `efx_ptp_worker()`, and `__efx_siena_rx_skb_attach_timestamp()` to understand initialization, runtime work, and datapath attachment.
