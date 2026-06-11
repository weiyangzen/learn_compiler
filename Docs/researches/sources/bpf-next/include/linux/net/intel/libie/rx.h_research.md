# Research: sources/bpf-next/include/linux/net/intel/libie/rx.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/net/intel/libie/rx.h`
- Purpose: receive-path constants and packet-type parsing helper for libie drivers.
- Important symbols: `LIBIE_MAX_RX_BUF_LEN`, `LIBIE_RX_BUF_LEN()`, `LIBIE_MAX_RX_FRM_LEN()`, `LIBIE_MAX_MTU`, `LIBIE_RX_PT_NUM`, `libie_rx_pt_lut`, `libie_rx_pt_parse()`.
- Dependencies/integration: built atop `net/libeth/rx.h`; converts hardware packet type indexes into parsed `struct libeth_rx_pt` records.
- Risks/study notes: `libie_rx_pt_parse()` clamps out-of-range packet types to entry 0, so bad descriptor values fail soft rather than fault. MTU/frame limits are expressed as the min of SW and HW constraints.
