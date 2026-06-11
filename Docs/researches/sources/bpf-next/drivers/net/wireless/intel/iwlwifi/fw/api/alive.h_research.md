# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/alive.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/alive.h`
Defines firmware ALIVE and related early-init ABI structs across several versions (`iwl_alive_ntf_v3`, `v7`, current `iwl_alive_ntf`), plus debug-address payloads, card-state flags, init-extended-cfg, radio-version, and error-recovery command headers. The important symbols are the status/flag bits (`ALIVE_RESP_*`, `IWL_ALIVE_STATUS_*`, `IWL_INIT_*`) and the packed layouts that transport/opmode code must parse exactly. Main risk is version skew: there are multiple alive formats with subtly different payloads, and callers must select the right one from firmware capability/version context.
