# Research: sources/bpf-next/drivers/net/ethernet/google/gve/gve_ptp.c

Source group: `group-002460-e8b2f7e59255`
Grouped report: `Docs/researches/groups/group-002460-e8b2f7e59255_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_ptp.c`
- Purpose: minimal NIC-clock/PTP support for periodic NIC timestamp sampling and RX hardware timestamp expansion.
- Important symbols: `gve_clock_nic_ts_read` issues adminq timestamp report and updates `last_sync_nic_counter`; `gve_ptp_do_aux_work` reschedules a 250ms calibration loop; `gve_init_clock` / `gve_teardown_clock` manage PTP object and DMA report buffer.
- Dependencies: adminq NIC timestamp reporting, kernel PTP clock registration, and `gve_priv` reset/adminq state bits.
- Integration role: `gve_main.c` conditionally initializes this when `nic_timestamp_supported`; RX DQO code later consumes `last_sync_nic_counter` to reconstruct full timestamps from 32-bit completion values.
- Risks: `gettimex64` and `settime64` are unimplemented (`-EOPNOTSUPP`), so this is not a fully steerable PHC; timestamp expansion accuracy depends on resync staying within roughly the documented ~2s ambiguity window.
- Study notes: teardown releases PTP first, then frees DMA buffer; auxiliary work skips reads during reset or when adminq is not OK.
