# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/reg.h

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/reg.h`
Purpose: master ath9k MMIO register map and silicon-revision feature matrix for MAC/PCU/QCU/DCU/RTC/GPIO/EEPROM/PCIe/PHY control. Important symbols: register offsets plus bitfields (`AR_ISR*`, `AR_IMR*`, `AR_Q*`, `AR_D*`, `AR_GPIO*`, `AR_WA*`, `AR_SREV_*`), with many address macros switching by `_ah->hw_version` or `AR_SREV_*` predicates. Dependencies/integration: includes `../reg.h`, assumes `REG_READ` and `struct ath_hw` layout, and is the compatibility layer every ath9k hardware path keys off. Risks/study notes: extremely revision-sensitive; wrong `AR_SREV_*` branch means touching the wrong register block, and there are repeated macro names/aliases (`AR_CFG_LED_*`, `AR_AES_MUTE_MASK*`, `AR_ISR_S0_*`) that are legal but easy to misread when auditing.
