# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n_rxreorder.h

Source group: `group-002826-c0e05dbf3392`
Grouped report: `Docs/researches/groups/group-002826-c0e05dbf3392_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n_rxreorder.h`
- Purpose: public header for RX reorder/BA constants, flags, and prototypes.
- Important symbols/config: timer defaults, BA window constants, packet-type values, bit positions for ADDBA/DELBA fields, `enum mwifiex_rxreor_flags`, and helper `mwifiex_reset_11n_rx_seq_num()`.
- Integration role: defines the numeric protocol constants shared by BA command handling and reorder code, and exports cleanup/update/event handlers to the rest of `mwifiex`.
- Dependencies: `mwifiex_private`, host command/event types, and Linux timer/list infrastructure via included transitive headers.
- Risks: this header contains both `mwifiex_11n_get_rxreorder_tbl()` and `mwifiex_11n_get_rx_reorder_tbl()` declarations, mirroring the inconsistency seen in `11n.h`. The constants here directly affect sequence-window arithmetic and packet typing, so off-by-one edits would be high risk.
- Study notes: `TYPE_DELBA_SENT/RECEIVE` and `RXREOR_*` flags are the main knobs that drive cleanup and special-case reorder behavior.
