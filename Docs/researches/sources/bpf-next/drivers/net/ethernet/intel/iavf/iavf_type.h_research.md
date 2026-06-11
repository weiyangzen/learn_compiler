# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_type.h

Source group: `group-002493-1251688c7ceb`
Grouped report: `Docs/researches/groups/group-002493-1251688c7ceb_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_type.h`
- Purpose: low-level hardware/descriptor ABI definitions and core hardware metadata structures.
- Important symbols: `IAVF_DESC_UNUSED`, `struct iavf_hw`, `struct iavf_rx_desc`, `struct iavf_tx_desc`, `struct iavf_tx_context_desc`, and the many descriptor bit masks for legacy/flex Rx and Tx context/data encoding.
- Dependencies/configuration: includes status, osdep, register, adminq, and device-id headers; uses kernel bit macros and fixed-size little-endian fields.
- Integration role: canonical descriptor/register ABI used heavily by `iavf_txrx.c`; also defines `struct iavf_eth_stats` used in virtchnl completion.
- Risks: descriptor bit definitions are shared truth for both legacy and flex formats; any mismatch with hardware layout breaks parsing/encoding silently. The file mixes old and new descriptor styles, so readers must track which path uses which mask family.
- Study notes: use this as the reference when decoding `FIELD_GET(...)` and `le64_get_bits(...)` calls in the datapath.
