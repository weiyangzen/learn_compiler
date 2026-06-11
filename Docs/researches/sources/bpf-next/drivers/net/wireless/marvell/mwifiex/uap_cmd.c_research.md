# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/uap_cmd.c

Source group: `group-002831-380128bbb467`
Grouped report: `Docs/researches/groups/group-002831-380128bbb467_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/uap_cmd.c`
- Purpose: uAP command preparation and AP config translation from cfg80211 structures into firmware TLVs/HostCmds.
- Important symbols/configuration: `mwifiex_set_secure_params()` maps auth/WPA/WPA2/WEP settings into `mwifiex_uap_bss_param`; `mwifiex_set_ht_params()/mwifiex_set_vht_params()/mwifiex_set_tpc_params()` mine beacon IEs; `mwifiex_uap_bss_param_prepare()` serializes the large BSS-config TLV set; `mwifiex_uap_prepare_cmd()` is the main command dispatcher; `mwifiex_uap_set_channel()` derives band/channel/secondary-channel config and refreshes domain/power tables on band changes; `mwifiex_config_start_uap()` applies config then starts BSS.
- Dependencies: cfg80211 beacon/AP settings, 11n/11ac helpers, many firmware TLV structs, and `mwifiex_send_cmd()`.
- Integration role: main AP-side control-plane serializer before commands hit firmware.
- Risks: several size/accounting paths are manual TLV pointer arithmetic; `mwifiex_set_uap_rates()` copies from `rate_ie + 1`, which intentionally includes the IE payload immediately after the header but is easy to misread; `mwifiex_uap_bss_param_prepare()` has one suspicious size increment in the RTS block using `sizeof(struct host_cmd_tlv_frag_threshold)` rather than RTS type size.
- Study notes: the file is best read as two layers: cfg80211-to-`bss_cfg` translators, then `bss_cfg`-to-TLV serializers.
