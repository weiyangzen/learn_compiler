# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/testmode_i.h

Source group: `group-002768-47e8524a1834`
Grouped report: `Docs/researches/groups/group-002768-47e8524a1834_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/testmode_i.h`
- Purpose: private netlink ABI definitions for WCN36xx testmode attributes and command IDs.
- Important symbols/config: `WCN36XX_TM_DATA_MAX_LEN`, `enum wcn36xx_tm_attr`, and `WCN36XX_TM_CMD_PTT`.
- Dependencies/integration: consumed by `testmode.c` policy parsing and reply construction.
- Risks/study notes: this is small but protocol-defining; the 5000-byte ceiling is the only visible payload bound for testmode binary blobs.
