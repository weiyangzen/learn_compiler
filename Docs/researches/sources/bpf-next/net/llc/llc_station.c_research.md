# Research: sources/bpf-next/net/llc/llc_station.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_station.c`
- Purpose: minimal station component for NULL-DSAP management traffic.
- Important symbols: event recognizers `llc_stat_ev_rx_null_dsap_xid_c()` / `_test_c()`, reply actions `llc_station_ac_send_xid_r()` / `_test_r()`, and registration hooks `llc_station_init()` / `llc_station_exit()`.
- Dependencies: plugs into `llc_input.c` through `llc_set_station_handler()`, uses `llc_alloc_frame()`, `llc_mac_hdr_init()`, and PDU builders.
- Integration role: handles DSAP 0 control frames that are neither SAP-bound nor connection-bound; everything else is dropped after station inspection.
- Risks/study notes: behavior is intentionally tiny. Only XID and TEST commands addressed to NULL DSAP get replies; no broader station FSM exists in this subset.
