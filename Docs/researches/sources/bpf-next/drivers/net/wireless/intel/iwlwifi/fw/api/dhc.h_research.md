# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/dhc.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/dhc.h`
Defines the Debug Host Command ABI used through `DEBUG_HOST_COMMAND`, including table-selection bits, payload header versioning, DHC TAS status response format, and an integration-side TWT operation trigger structure. `iwl_dhc_cmd`/`iwl_dhc_cmd_resp{,_v1}` are the key transport wrappers, and `index_and_mask` is a packed descriptor encoding table, target, and entry index. Main dependency is external types such as `bios_value_u32`; risk is high if callers misencode the descriptor bits or assume the wrong response version.
