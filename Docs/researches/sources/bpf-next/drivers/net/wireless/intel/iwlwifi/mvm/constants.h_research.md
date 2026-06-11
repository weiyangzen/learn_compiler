# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/constants.h

Source group: `group-002814-a17570126fff`
Grouped report: `Docs/researches/groups/group-002814-a17570126fff_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/constants.h`
- Purpose: central compile-time policy constants for MVM power save, BT coexistence, rate scaling, FTM, scan, TWT, and related behaviors.
- Important symbols/config: `IWL_MVM_BT_COEX_*` thresholds/features, `IWL_MVM_RS_*` retry/aggregation knobs, PS timeout values, `IWL_MVM_NON_TRANSMITTING_AP`, `IWL_MVM_AUTO_EML_ENABLE`, and many default booleans.
- Dependencies: included by behavior code such as `coex.c`; some values mirror firmware assumptions or units (`USEC_PER_MSEC`, TU, percentages).
- Integration role: these macros are effectively the default tuning surface for multiple subsystems without runtime parsing.
- Risks/study notes: behavior can change materially from a single constant edit; several values are feature toggles disguised as macros, so grep by name when tracing policy decisions.
