# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_msg.h

Source group: `group-002437-272e10c7145f`
Grouped report: `Docs/researches/groups/group-002437-272e10c7145f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_msg.h`
- Purpose: wire-format header for Chelsio CPL/ULP work requests and replies. It defines opcodes, error/status enums, protocol mode flags, and the packed structs/macros used to talk to firmware/ASIC offload engines.
- Important symbols/configuration: `CPL_*` opcode enum, `enum CPL_error`, `ULP_MODE_*`, `union opcode_tid`, `MK_OPCODE_TID`, `GET_TID`, `struct rss_header`, `struct work_request_hdr`, connection open/accept/establish structs, `cpl_tx_pkt*`, `cpl_tx_data`, ULP scatter/gather structs, TLS/security message structs (`cpl_tx_sec_pdu`, `cpl_tx_tls_sfo`, `cpl_tls_data`, `cpl_rx_tls_cmp`), and many field encoders/decoders.
- Dependencies: `<linux/types.h>`, kernel endian conversion/macros (`__be*`, `be32_to_cpu`), and `__LITTLE_ENDIAN_BITFIELD`-controlled bitfield layout.
- Integration role: central ABI between driver and hardware/firmware for TCP offload, RDMA, iSCSI, TLS, tunneling, RX/TX packet steering, and queue update events. Any code constructing WRs or parsing CPLs depends on this file being exact.
- Risks: extremely layout-sensitive. T4/T5/T6 variants coexist (`cpl_t5_*`, `cpl_t6_*`) and differ in field placement. Bitfields are endianness-dependent. There are visible maintenance hazards: duplicate macro names/redefinitions (`RXF_SYN_*`, `ULPTX_CMD_*`, `ULPTX_NSGE_*`, `ULP_TX_SC_MORE_*`) and one likely typo/bug, `ULP_TXPKT_DATAMODIFY__M`, which is referenced but not defined.
- Study notes: the recurring pattern is “packed struct + `*_S/M/V/G` macros.” `WR_HDR` injects the common work-request prefix; `opcode_tid` is the core discriminator for most CPLs.
