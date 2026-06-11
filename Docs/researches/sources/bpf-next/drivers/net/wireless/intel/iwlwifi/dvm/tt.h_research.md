# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/tt.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/tt.h`
Declares the thermal throttling state machine contract: constants (`IWL_TT_CT_KILL_MARGIN`, `IWL_ABSOLUTE_MAX`), state enum `iwl_tt_state`, antenna restriction enum, and the `iwl_tt_restriction`, `iwl_tt_trans`, and `iwl_tt_mgmt` structures. `iwl_tt_mgmt` is the central per-device state shared by `tt.c`, including optional debug-only `tt_previous_temp`, dynamic tables, and timer objects. ABI risk is low externally but layout varies with `CONFIG_IWLWIFI_DEBUG`, and the advanced throttling tables must match the state count exactly.
