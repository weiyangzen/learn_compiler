# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_dcb.h

Source group: `group-002487-5231410be7ef`
Grouped report: `Docs/researches/groups/group-002487-5231410be7ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_dcb.h`
- Purpose: shared DCB definitions for TLV formats, DCB status values, packet-buffer sizing math, and public prototypes used by the driver.
- Important symbols/configuration: TLV/OUI/subtype constants for IEEE 802.1Qaz and CEE; packed wire-layout structs (`i40e_lldp_org_tlv`, `i40e_cee_feat_tlv`, `i40e_cee_app_prio`); `struct i40e_rx_pb_config`; `enum i40e_dcb_arbiter_mode`; buffer/watermark macros such as `I40E_STD_DV_TC`.
- Dependencies/integration: includes `i40e_type.h` for core hardware/config types and exports the API surface implemented in `i40e_dcb.c`.
- Risks/study notes: `#pragma pack(1)` is relied on for ABI-exact TLV overlays, so field changes are wire-format sensitive. The math macros are 10G-centric in places (`I40E_PCIRTT_LINK_SPEED_10G`, `I40E_INTERFACE_DELAY_10G_*`), matching comments that other speeds are not fully modeled here.
