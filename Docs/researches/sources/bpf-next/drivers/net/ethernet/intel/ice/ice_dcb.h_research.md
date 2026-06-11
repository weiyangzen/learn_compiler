# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dcb.h

Source group: `group-002496-60876cb91553`
Grouped report: `Docs/researches/groups/group-002496-60876cb91553_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dcb.h`
Purpose: DCB/DCBX protocol constants, TLV bitfield definitions, packed wire-layout structs for LLDP/CEE TLVs, and public APIs with `CONFIG_DCB` stubs.

- Important symbols/config: DCBX status values; OUI/subtype constants for IEEE, CEE, and DSCP vendor TLVs; TLV header bit masks/shifts; TLV IDs and fixed lengths used when building MIBs; packed structs `ice_lldp_org_tlv`, `ice_cee_tlv_hdr`, `ice_cee_feat_tlv`, `ice_cee_app_prio`.
- Dependencies: `ice_type.h` for core types/config structs; `<scsi/iscsi_proto.h>` for iSCSI port constant.
- Integration role: protocol/encoding boundary shared by `ice_dcb.c`, DCB library code, and netlink-facing logic; the `#ifdef CONFIG_DCB` API surface controls whether DCB support is compiled as real logic or no-op shims.
- Risks/study notes: packed struct and bitfield constants are wire-format sensitive; DSCP TLV support is vendor-specific here, not generic DCBX; when `CONFIG_DCB` is off, callers get success/no-op behavior for several AQ helpers, which affects feature detection paths.
