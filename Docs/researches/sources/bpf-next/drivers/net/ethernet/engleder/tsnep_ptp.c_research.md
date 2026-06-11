# Research: sources/bpf-next/drivers/net/ethernet/engleder/tsnep_ptp.c

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_ptp.c`
- Purpose: TSNEP PTP/PHC support and netdev hardware timestamp configuration.
- Important symbols: `tsnep_get_system_time()` provides a stable 64-bit read by rereading the high dword; `tsnep_ptp_hwtstamp_get/set()` expose RX/TX timestamp policy; `tsnep_ptp_adjfine/adjtime/gettimex64/settime64/getcyclesx64()` implement `ptp_clock_info`.
- Dependencies: uses TSNEP system-time/counter registers, `ptp_clock_register()`, kernel hwtstamp config types, and `adapter->hwtstamp_config` consumed by the main RX/TX paths.
- Integration role: `tsnep_ptp_init()` seeds default `HWTSTAMP_FILTER_NONE`/`HWTSTAMP_TX_OFF`, registers the PHC, and stores callbacks in `adapter->ptp_clock_info`; cleanup unregisters it.
- Risks/study notes: fine-adjust math assumes 8 ns hardware clock cycles and encodes a signed fractional rate offset into `ECM_CLOCK_RATE`. Time writes require the documented “high buffered, low commits” ordering and are serialized with `ptp_lock`. RX filter policy is intentionally collapsed to `HWTSTAMP_FILTER_ALL` for many request types rather than preserving exact protocol selectivity.
