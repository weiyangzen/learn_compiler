# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dcb_lib.h

Source group: `group-002496-60876cb91553`
Grouped report: `Docs/researches/groups/group-002496-60876cb91553_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dcb_lib.h`
Purpose: public DCB library interface and small inline helpers/stubs.

- Important symbols/config: result codes `ICE_DCB_HW_CHG_RST`, `ICE_DCB_NO_HW_CHG`, `ICE_DCB_HW_CHG`; exported orchestration APIs such as `ice_pf_dcb_cfg`, `ice_pf_dcb_recfg`, `ice_init_pf_dcb`, `ice_dcb_process_lldp_set_mib_change`; helper inlines `ice_find_q_in_range`, `ice_set_cgd_num`, `ice_is_dcb_active`, `ice_get_pfc_mode`.
- Dependencies: includes top-level driver headers (`ice.h`, `ice_base.h`, `ice_lib.h`) and mirrors `CONFIG_DCB` on/off compilation behavior.
- Integration role: the consumable interface for the rest of the driver; non-DCB builds degrade behavior to fixed one-TC defaults.
- Risks/study notes: `CONFIG_DCB` stubs are intentionally permissive in some places and can hide absent functionality during call-site review; `ice_set_cgd_num` shows the direct TX context field used to tag traffic class.
