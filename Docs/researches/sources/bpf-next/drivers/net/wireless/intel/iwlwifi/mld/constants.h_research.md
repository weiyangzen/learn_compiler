# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/constants.h

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/constants.h`
Central compile-time tuning constants for MLD behavior: beacon-loss thresholds, power-save timeouts, RSSI thresholds, EMLSR thresholds, FTM defaults, scan timers, and feature toggles such as `IWL_MLD_AUTO_EML_ENABLE`. These constants are consumed broadly across MLD subsystems and effectively encode product policy.

Integration role is cross-cutting configuration without runtime mutability. Study note: there is a duplicate `#define IWL_MLD_PS_SNOOZE_INTERVAL 25`; it is harmless because the value matches, but it is a maintenance smell.
