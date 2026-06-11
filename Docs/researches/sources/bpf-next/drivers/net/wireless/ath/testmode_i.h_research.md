# Research: sources/bpf-next/drivers/net/wireless/ath/testmode_i.h

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/testmode_i.h`
- Purpose: Internal ATH testmode protocol/version definitions.
- Important symbols: `ATH_TESTMODE_VERSION_MAJOR/MINOR`, `ATH_TM_DATA_MAX_LEN`, `ATH_FTM_EVENT_MAX_BUF_LENGTH`, `enum ath_tm_attr`, `enum ath_tm_cmd`.
- Dependencies/config: None beyond standard headers in consumers.
- Integration role: Stable-ish command/attribute namespace for nl80211 testmode operations, especially WMI and FTM firmware passthrough.
- Risks: This is effectively a userspace ABI; incompatible changes require major-version bumps. WMI/FTM payload size limits are hard-coded.
- Study notes: `ATH_TM_CMD_WMI_FTM` describes segmented firmware transport semantics in comments, but implementation is outside this subset.
