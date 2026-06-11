# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/binding.c

Source group: `group-002814-a17570126fff`
Grouped report: `Docs/researches/groups/group-002814-a17570126fff_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/binding.c`
- Purpose: manages PHY/MAC binding commands between active interfaces and firmware PHY contexts.
- Important symbols: `iwl_mvm_binding_cmd()` builds `iwl_binding_cmd`; `iwl_mvm_iface_iterator()` collects MAC id/color pairs sharing a PHY context; `iwl_mvm_binding_update()` chooses ADD/MODIFY/REMOVE; `iwl_mvm_get_lmac_id()` selects 2.4 vs 5 GHz LMAC for CDB-capable firmware.
- Dependencies: mac80211 active-interface iteration, firmware capability checks (`BINDING_CDB_SUPPORT`, `CDB_SUPPORT`), and `iwl_mvm_sf_update()` power/save-flow coordination.
- Integration role: keeps firmware binding state aligned when VIFs are added/removed from a PHY context, which is prerequisite for channel context and MAC operation.
- Risks/study notes: `MAX_MACS_IN_BINDING` is enforced with WARNs; binding changes are coupled to SF updates, so failures can block interface transitions. Follow with phy-ctxt/mac-ctxt code when studying setup/teardown flows.
