# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lan_tx_rx.h

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lan_tx_rx.h`
- Purpose: low-level transmit/receive descriptor formats, queue context layouts, and related bit definitions for the ICE LAN datapath.
- Important symbols: RX descriptors (`union ice_32byte_rx_desc`, `union ice_32b_rx_flex_desc`, `struct ice_32b_rx_flex_desc_nic`, `..._nic_2`), TX descriptors (`struct ice_tx_desc`, `struct ice_tx_ctx_desc`), filter programming descriptor `struct ice_fltr_desc`, queue contexts `struct ice_rlan_ctx`, `struct ice_tlan_ctx`, and `struct ice_txtime_ctx`.
- ABI role: this header is effectively the software view of the NIC descriptor ABI. Bit masks such as `ICE_TXD_QW1_CMD_M`, status/error enums, RxDID values, and context field shifts are consumed by fast-path code and control-plane queue setup.
- Dependencies: standard endianness types plus common ICE constants/macros. Many values are hardware-defined field positions and sizes.
- Integration role: central shared header for datapath setup and packet completion parsing; other modules will program rings and decode descriptors using these exact layouts.
- Risks: descriptor/layout drift would be catastrophic. The file mixes legacy and flexible RX descriptor variants, so callers must select the right struct based on queue configuration. Field units differ by context (`bytes`, `dwords`, `128-byte units`), making misuse easy.
- Study notes: useful anchors are `enum ice_rxdid` for flex profile selection, `enum ice_tx_desc_cmd_bits` for transmit command encoding, and the `ice_rlan_ctx`/`ice_tlan_ctx` structs for queue bring-up semantics.
