# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/tt.c

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/tt.c`
Implements DVM thermal throttling policy, with both legacy threshold-based handling and advanced table-driven state transitions (`tt_range_*`, `restriction_range`) across `IWL_TI_0..IWL_TI_CT_KILL`. Key entry points are `iwl_tt_handler()`, `iwl_tt_enter_ct_kill()`, `iwl_tt_exit_ct_kill()`, `iwl_tt_initialize()`, and `iwl_tt_exit()`, and they integrate with mac80211 queue stop/wake, firmware power-mode updates, RXON HT flag changes, CSR toggles, timers, and workqueues. Main risks are async state races around timers/work and rollback paths when `iwl_power_update_mode()` fails; study this alongside `tt.h` and the surrounding `priv->status`/temperature update flow.
