# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/t3_cpl.h

Source group: `group-002431-156ab68b6a42`
Grouped report: `Docs/researches/groups/group-002431-156ab68b6a42_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/t3_cpl.h`
- Purpose: protocol/control-plane header defining Chelsio CPL opcodes, work-request headers, RSS headers, and the binary layouts for NIC/offload messages exchanged with the ASIC/firmware.
- Important symbols/configuration: `enum CPL_opcode` is the opcode namespace; `struct rss_header` and `struct work_request_hdr` are the common ingress/egress headers; WR field macros such as `V_WR_OP`, `V_WR_LEN`, `F_WR_SOP`, `F_WR_EOP`, `F_WR_COMPL` are central to Tx formatting. Data-path-specific structs used in `sge.c` include `cpl_tx_pkt`, `cpl_tx_pkt_lso`, `cpl_rx_pkt`, `cpl_trace_pkt`, and `sgl`-related WR packing assumptions.
- Dependencies: endian-bitfield selection via `__LITTLE_ENDIAN_BITFIELD` / `__BIG_ENDIAN_BITFIELD`; Linux integer types; conditional `CHELSIO_FW` changes some layouts (`WR_HDR`, `RSS_HDR`) between driver and firmware builds.
- Integration role: `sge.c` uses this file as the ABI contract when constructing Ethernet/offload work requests and when decoding received packet metadata such as checksum state, VLAN validity, interface index, and RSS/hash type.
- Risks: bitfield-bearing structs are architecture-sensitive; misuse across endian configurations would be catastrophic. The `CHELSIO_FW` condition means host and firmware builds intentionally see different prefixes, so callers must use the right compilation context.
- Study notes: focus first on `work_request_hdr`, `cpl_tx_pkt`, `cpl_tx_pkt_lso`, `cpl_rx_pkt`, and `rss_header`; those are the parts directly exercised by the visible SGE datapath.
