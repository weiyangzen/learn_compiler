# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/quota.c

Source group: `group-002817-c7f42fad7e6a`
Grouped report: `Docs/researches/groups/group-002817-c7f42fad7e6a_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/quota.c`

Purpose: computes and uploads firmware time quotas for active bindings/PHY contexts, with special handling for a single low-latency binding and optional debugfs minimum quotas.

Important symbols/configuration:
- `QUOTA_100` is `IWL_MVM_MAX_QUOTA`; `QUOTA_LOWLAT_MIN` reserves a minimum percentage for low-latency mode.
- `struct iwl_mvm_quota_iterator_data` accumulates active interface counts, binding colors, low-latency presence, and debugfs quota minima per binding.
- `iwl_mvm_quota_iterator()` filters to active station/AP/adhoc/monitor interfaces, maps them to `deflink.phy_ctxt->id`, and records per-binding demand.
- `iwl_mvm_update_quotas()` skips work when firmware has dynamic quota support or during HW restart, then:
  - counts active MACs,
  - optionally reserves `QUOTA_LOWLAT_MIN` for the only low-latency binding,
  - otherwise splits quota evenly,
  - applies remainder to the first valid binding,
  - compares with `mvm->last_quota_cmd` and suppresses insignificant changes unless forced.

Dependencies:
- Depends on binding/PHY context identity through `deflink.phy_ctxt`.
- Uses `iwl_mvm_quota_cmd_size()` / `iwl_mvm_quota_cmd_get_quota()` helpers from `mvm.h` to abstract command version differences.

Integration role:
- Part of runtime airtime scheduling between interfaces/bindings; likely triggered after interface/link/power/latency topology changes.
- Persists last-sent quotas in `mvm->last_quota_cmd` to avoid expensive firmware churn.

Risks:
- Logic assumes current “PHY ID == binding ID”.
- Only the single-low-latency-binding case gets special reservation; multiple low-latency bindings fall back to equal split.
- Remainder assignment to the first binding is simple but may bias results slightly.

Study notes:
- This file is policy, not just packing: understand the low-latency reservation rule before the command layout details.
- The “don’t resend practically unchanged quotas” optimization is intentional and part of runtime stability.
