# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_rx.c

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_rx.c`
- Purpose: EF100 RX datapath implementation, from event completion through prefix parsing, checksum/FCS handling, representor dispatch, GRO submission, and RX ring doorbell updates.
- Key symbols: `PREFIX_*` macros decode packed RX prefix fields from `ef100_regs.h`; `ef100_rx_buf_hash_valid()` exposes RSS-hash validity; `__ef100_rx_packet()` is the main packet-consume path; `ef100_rx_packet()` prepares a buffer after DMA sync; `efx_ef100_ev_rx()` consumes merged RX events; `ef100_rx_write()` posts RX descriptors and rings the hardware doorbell.
- Dependencies: tightly coupled to `struct efx_channel`, `efx_rx_queue`, `efx_rx_buffer`, DMA helpers from `rx_common.h`, MMIO writes from `io.h`, EF100 register field definitions, and optional representor support under `CONFIG_SFC_SRIOV`.
- Integration role: `efx_rx_flush_packet()` in `efx.h` indirect-calls `__ef100_rx_packet()` for EF100 NICs; event processing in `efx_channels.c` eventually reaches `efx_ef100_ev_rx()`; representor traffic is diverted with `efx_ef100_find_rep_by_mport()` / `efx_ef100_rep_rx_packet()`.
- Risks: heavy reliance on packed-prefix bitfield layout and endian conversions; `receive_skb` special channels are explicitly unsupported and discarded; ingress mport mismatch drops traffic; checksum handling treats a specific L3-class code as an IP-header-checksum error; ownership differs for representor RX, so buffer lifecycle is easy to get wrong.
- Study notes: trace RX in two phases: event path (`efx_ef100_ev_rx()` -> `ef100_rx_packet()`) and flush path (`efx_rx_flush_packet()` -> `__ef100_rx_packet()`); note the `wmb()` ordering before RX doorbell writes and before credit-grant work scheduling.
