# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/testmode.c

Source group: `group-002768-47e8524a1834`
Grouped report: `Docs/researches/groups/group-002768-47e8524a1834_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/testmode.c`
- Purpose: cfg80211 testmode entrypoint for factory/PTT-style firmware messages, either synthesizing a build/version reply or forwarding opaque payloads through `wcn36xx_smd_process_ptt_msg()`.
- Important symbols/config: `wcn36xx_tm_policy`, local packed `struct build_release_number`, `wcn36xx_tm_cmd_ptt()`, and top-level dispatcher `wcn36xx_tm_cmd()`.
- Dependencies/integration: depends on netlink attribute parsing, cfg80211 testmode reply SKBs, and the SMD PTT transport; reply data is carried in the same `ftm_rsp_msg` wire format defined in `testmode.h`.
- Risks/study notes: request payload is user-provided binary data up to `WCN36XX_TM_DATA_MAX_LEN`; code trusts embedded `msg_body_length` enough to forward/debug it, so message-format auditing is worth extra care.
