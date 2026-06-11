# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/testmode.c

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/testmode.c`
- Purpose: nl80211 testmode support for starting/stopping UTF firmware, sending WMI/TLV test commands, and relaying UTF-originated events back to userspace.
- Important symbols: netlink policy `ath10k_tm_policy`, event handlers `ath10k_tm_event_{unsegmented,segmented}`, main command dispatcher `ath10k_tm_cmd()`, UTF lifecycle helpers `ath10k_tm_cmd_utf_{start,stop}`, firmware fetching helpers, and segmented TLV sender `ath10k_tm_cmd_tlv()`.
- Configuration: testmode command encoding is attribute-driven; TLV mode shares the same command value as GET_VERSION and is disambiguated by presence of `ATH10K_TM_ATTR_DATA`. UTF firmware loading tries API 2 naming first, then falls back to legacy `utf.bin`.
- Dependencies: cfg80211 testmode APIs, netlink, firmware loader, ath10k core/HIF/WMI/HW/debug, and optional code-swap initialization.
- Integration role: isolates factory/test firmware flows from normal runtime. It powers up the bus in `ATH10K_FIRMWARE_MODE_UTF`, starts core with alternate firmware components, and captures UTF WMI events before normal ath10k/mac80211 code sees them.
- Risks/study notes: state handling is delicate. UTF mode only works from `ATH10K_STATE_OFF`; event segmentation uses shared mutable fields (`expected_seq`, `data_pos`, `eventdata`) under `data_lock`; and failure paths must unwind firmware, power, and code-swap state consistently.
