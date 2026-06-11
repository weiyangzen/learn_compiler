# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/pmc.h

Source group: `group-002767-97b2f1961065`
Grouped report: `Docs/researches/groups/group-002767-97b2f1961065_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/pmc.h`
- Purpose: public PMC interface for the rest of the driver.
- Important symbols/config: `enum wcn36xx_power_state` currently models only `WCN36XX_FULL_POWER` and `WCN36XX_BMPS`; declarations expose BMPS entry/exit and keep-alive helper functions.
- Dependencies/integration: included by code that needs to switch firmware power states, primarily the mac80211 control path in `main.c`.
- Risks/study notes: the power-state model is intentionally small and does not represent transitional/error states, so callers rely on external synchronization and firmware return values rather than richer local state tracking.
