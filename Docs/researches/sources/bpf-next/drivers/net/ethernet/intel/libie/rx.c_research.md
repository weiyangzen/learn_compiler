# Research: sources/bpf-next/drivers/net/ethernet/intel/libie/rx.c

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/libie/rx.c`
Purpose: lookup table mapping Intel hardware packet-type encodings to parsed `libeth_rx_pt` metadata, including XDP hash-type hints.

Important symbols/configuration: macro family `LIBIE_RX_PT*` and exported LUT `libie_rx_pt_lut[LIBIE_RX_PT_NUM]`.

Dependencies: `linux/net/intel/libie/rx.h`, symbol namespace `LIBIE`, and `LIBETH` packet-type enums/structures.

Integration role: shared O(1) parser table for Intel drivers like i40e/ice/iavf-style packet types, avoiding per-driver decode logic.

Risks: table correctness is ABI-sensitive; macro expansion is dense and nontrivial to audit. If hardware packet-type definitions change, this LUT must stay synchronized.

Study notes: best read by expanding the macro families mentally into categories: raw L2/L3, IPv4/IPv6, and tunneled variants. The file is data-centric rather than algorithmic.
