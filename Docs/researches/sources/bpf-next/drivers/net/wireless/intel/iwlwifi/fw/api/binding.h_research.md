# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/binding.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/binding.h`
Provides command ABI for binding MAC contexts to PHY contexts and distributing time quota across bindings, with v1/v2 variants and `MAX_BINDINGS`/`MAX_MACS_IN_BINDING` limits. Important structures are `iwl_binding_cmd{,_v1}` and `iwl_time_quota_cmd{,_v1}`, with newer quota entries adding `low_latency`. Integration role is scheduler/mac-phy orchestration in newer firmware APIs; risks are struct-version mismatch and assumptions around the fourth binding slot meaning auxiliary vs real binding depending on hardware mode.
