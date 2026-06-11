# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lib.h

Source group: `group-002501-98471387447a`
Grouped report: `Docs/researches/groups/group-002501-98471387447a_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lib.h`

- Purpose: public interface for the VSI/library helpers implemented in `ice_lib.c`, plus a few small configuration constants for L2 tag extraction behavior and VSI init/rebuild flags.
- Important symbols/configuration:
  - Flags: `ICE_VSI_FLAG_INIT` and `ICE_VSI_FLAG_NO_INIT` distinguish “create new hardware VSI” vs “reuse/update existing hardware VSI,” especially in rebuild flows.
  - L2 tag extraction definitions: `ICE_L2TSEL_QRX_CONTEXT_REG_IDX`, `ICE_L2TSEL_BIT_OFFSET`, and `enum ice_l2tsel` define the Rx queue context bit manipulated by `ice_vsi_update_l2tsel`.
  - Exposed lifecycle APIs: `ice_vsi_setup`, `ice_vsi_cfg`, `ice_vsi_rebuild`, `ice_vsi_release`, `ice_vsi_delete`, `ice_vsi_alloc`, `ice_vsi_free`, `ice_vsi_close`, `ice_vsi_decfg`, `ice_ena_vsi`, `ice_dis_vsi`.
  - Exposed runtime helpers: RSS, TC, LLDP, stats, interrupt programming, reset waiting, link/bandwidth, VLAN zero handling, security/local-loopback updates, default-VSI selection, feature support.
- Dependencies:
  - Includes `ice.h` and `ice_vlan.h`, so it depends on core driver type definitions (`struct ice_vsi`, `struct ice_pf`, AQ enums, feature enums) and VLAN helper types.
  - The header is narrow in policy but wide in surface area: many subsystems include it to reach VSI management routines.
- Integration role:
  - Serves as the contract layer between this implementation file and the rest of the ICE driver.
  - Exposes both low-level hardware helpers (`ice_write_qrxflxp_cntxt`, `ice_write_itr`) and higher-level orchestration entrypoints (`ice_vsi_setup`, `ice_vsi_cfg_tc`, `ice_vsi_release`), so callers can span init, runtime reconfiguration, and teardown without touching internals from `ice_lib.c`.
- Risks and study notes:
  - The API surface is large; correctness depends on callers respecting sequencing requirements that are documented in comments but not enforced by types.
  - Several functions mutate hardware state directly, so this header is effectively ABI-like inside the driver: changing signatures or semantics would ripple across queue setup, reset, RSS, SR-IOV, and VLAN/security paths.
  - Good entrypoints for study are `ice_vsi_setup`, `ice_vsi_cfg_tc`, `ice_vsi_rebuild`, and `ice_vsi_release`, since they summarize the major lifecycle phases exported by this module.
