# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/testmode.h

Source group: `group-002768-47e8524a1834`
Grouped report: `Docs/researches/groups/group-002768-47e8524a1834_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/testmode.h`
- Purpose: declares the packed testmode/PTT message shapes and the optional `wcn36xx_tm_cmd()` interface.
- Important symbols/config: `struct ftm_rsp_msg`, `struct ftm_payload`, `MSG_GET_BUILD_RELEASE_NUMBER`, and the `CONFIG_NL80211_TESTMODE` stubbed/no-op fallback.
- Dependencies/integration: shared by testmode control code and any caller constructing the binary payload ABI.
- Risks/study notes: packed flexible-array message layouts are ABI-sensitive; any size or alignment mismatch would directly break userspace-driver exchange.
