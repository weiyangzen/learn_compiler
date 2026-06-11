# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_rx.h

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_rx.h`
- Purpose: RX-side DPMAIF interface contract. Defines the DL PIT descriptor layout (`struct dpmaif_pit`), bitfields for payload/message PIT entries, and exported RX/BAT lifecycle APIs.
- Important symbols: `NETIF_MASK`, `PKT_TYPE_IP4/IP6`; PD PIT fields (`PD_PIT_DATA_LEN`, `PD_PIT_BUFFER_ID`, `PD_PIT_CONT`); MSG PIT fields for network type/channel/checksum/hash/flow metadata; APIs like `t7xx_dpmaif_rxq_init()`, `t7xx_dpmaif_rx_buf_alloc()`, `t7xx_dpmaif_napi_rx_poll()`.
- Dependencies/integration: Pulls queue/control types from `t7xx_hif_dpmaif.h`; this header is the ABI map shared by RX implementation and upper netdev code (`t7xx_netdev.c` consumes `PKT_TYPE_IP6` and NAPI poll entrypoint).
- Risks/study notes: Bitfield definitions are hardware-coupled and endian-sensitive (`__le32` everywhere). Study alongside the RX implementation and `t7xx_reg.h` to see how PIT producer/consumer indices and BAT ownership are programmed.
