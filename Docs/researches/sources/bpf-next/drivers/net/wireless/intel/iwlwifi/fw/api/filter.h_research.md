# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/filter.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/filter.h`
Provides the multicast filter command payload for `MCAST_FILTER_CMD`, with per-port address lists, `pass_all`, `filter_own`, and a flexible array of MAC addresses. Its role is straightforward firmware receive filtering configuration tied to a BSSID/context. The main risk is ABI correctness for the variable-length tail: the comment explicitly requires DWORD-aligned padding, so builders must not treat `addr_list[]` as a naïve packed byte blob.
