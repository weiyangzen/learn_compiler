# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_rx.h

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_rx.h`
Purpose: PF RX descriptor, response-header, buffer, stats, and queue-state definitions. Key symbols/config: `struct octep_oq_desc_hw`, offload flag helpers like `OCTEP_RX_CSUM_VERIFIED()`, response headers `octep_oq_resp_hw` / `_ext`, `struct octep_rx_buffer`, `struct octep_oq_stats`, `struct octep_iface_rx_stats`, and `struct octep_oq`. Dependencies/integration: these layouts are consumed by both RX data-path code and hardware register setup code. Risks/study notes: size assertions and bit definitions make this a firmware/hardware ABI surface; the runtime subtraction of `OCTEP_OQ_RESP_HW_EXT_SIZE` from usable buffer space depends on `fw_info.rx_ol_flags` being accurate.
