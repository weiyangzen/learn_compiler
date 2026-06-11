# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_protocol_type.h

Source group: `group-002502-f5e986020de4`
Grouped report: `Docs/researches/groups/group-002502-f5e986020de4_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_protocol_type.h`
- Purpose: defines protocol/type enums, metadata bit meanings, protocol header structs, and extraction-table structures used for packet classification and recipe/key-building logic.
- Important symbols: `enum ice_protocol_type`, `enum ice_prot_id`, `enum ice_sw_tunnel_type`, metadata flag macros like `ICE_PKT_VLAN_MASK`/`ICE_PKT_TUNNEL_MASK`, `union ice_prot_hdr`, `struct ice_protocol_entry`, `struct ice_prot_ext_tbl_entry`, `struct ice_prot_lkup_ext`.
- Dependencies/configuration: tied to kernel networking types (`ETH_ALEN`, `__be16`, `__be32`, `__be64`) and to recipe/key-builder concepts via `ICE_NUM_WORDS_RECIPE`, `ICE_MAX_CHAIN_RECIPE`, and `struct ice_fv_word` from shared code.
- Integration role: central vocabulary/header-layout definition layer for parser/profile/recipe code; it maps software protocol concepts to hardware IDs and provides structs for offset extraction.
- Risks: many constants encode hardware protocol IDs and metadata layouts directly, so mistakes propagate into classification and rule programming; mixed semantic reuse of `255` for both metadata protocol and invalid protocol needs careful caller handling.
- Study notes: the MDID comments are valuable reference material for interpreting parser results and metadata-based lookups; `ICE_VNI_OFFSET` and the protocol-header structs are the ABI-relevant pieces for tunnel-aware extraction logic.
