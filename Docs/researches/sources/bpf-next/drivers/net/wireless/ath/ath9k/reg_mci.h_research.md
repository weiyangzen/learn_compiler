# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/reg_mci.h

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/reg_mci.h`
Purpose: register map for MCI, the message-based WLAN/Bluetooth coexistence interface. Important symbols: command registers (`AR_MCI_COMMAND*`), interrupt enables/status (`AR_MCI_INTERRUPT_*`), RX-message subtype masks, coexistence policy registers (`AR_BTCOEX_CTRL*`, weights, gain/power thresholds), and default interrupt-mask aggregates. Dependencies/integration: consumed by BTCOEX/MCI control paths; many fields correspond to firmware/hardware message formats rather than standard MAC data flow. Risks/study notes: message/interrupt taxonomy is split across raw/enabled/per-message masks; debugging usually requires tracking both `AR_MCI_INTERRUPT_*` and `AR_MCI_INTERRUPT_RX_MSG_*` simultaneously.
