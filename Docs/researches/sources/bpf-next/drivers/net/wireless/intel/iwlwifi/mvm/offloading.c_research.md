# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/offloading.c

Source group: `group-002817-c7f42fad7e6a`
Grouped report: `Docs/researches/groups/group-002817-c7f42fad7e6a_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/offloading.c`

Purpose: builds and sends the protocol offload command used for WoWLAN/D3 ARP/IPv6 Neighbor Solicitation/BTM offload, plus writes QoS sequence state for WoWLAN resume.

Important symbols/configuration:
- `iwl_mvm_set_wowlan_qos_seq()` stores QoS sequence numbers minus `0x10` because firmware increments before use while the host stores the next value to use.
- `iwl_mvm_send_proto_offload()` selects one of four command layouts (`v1`, `v2`, `v3_small`, `v4`) based on firmware flags and command version.
- IPv6 offload construction is heavily feature-gated:
  - new NS offload layouts use `iwl_ns_config` + `iwl_targ_addr`,
  - older layouts copy raw IPv6 addresses into fixed arrays.
- Tentative IPv6 addresses are skipped only when NS offload is enabled, to avoid RFC4862 violations while still waking the host when offload is disabled.
- Common enable bits include `IWL_D3_PROTO_OFFLOAD_ARP`, `IWL_D3_PROTO_IPV4_VALID`, `IWL_D3_PROTO_IPV6_VALID`, `IWL_D3_PROTO_OFFLOAD_NS`, and optionally `IWL_D3_PROTO_OFFLOAD_BTM`.

Dependencies:
- Reads per-interface IPv6/offload state from `struct iwl_mvm_vif` and `ieee80211_vif`.
- Uses kernel IPv6 helpers like `addrconf_addr_solict_mult()` and firmware capability flags from `ucode_capa.flags`.

Integration role:
- Called during suspend/WoWLAN configuration to push host-offload settings into firmware.
- Bridges Linux netdev/mac80211 address state into firmware-specific protocol offload formats.

Risks:
- Layout/version selection is delicate; `ver < 4` on the large v4 path changes the data pointer and size because older firmware lacks `sta_id` in the command prefix.
- The loop writing `addrs[i]` while skipping tentative addresses leaves gaps if addresses are skipped; that is intentional in code shape but worth checking against FW expectations.
- Only `arp_addr_list[0]` is used for IPv4 offload.

Study notes:
- Read the function by capability branch first; each branch defines a different ABI.
- The command’s “enabled” bitmap is assembled independently of the chosen struct layout.
