# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/Kconfig

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/Kconfig`
Purpose: build-time feature selection for the `carl9170` USB 802.11n driver. Important symbols/config: main `CARL9170` tristate selects `ATH_COMMON`, `FW_LOADER`, `CRC32`; optional `CARL9170_LEDS`, `CARL9170_DEBUGFS`, hidden `CARL9170_WPC`, and opt-in `CARL9170_HWRNG` with an explicit security warning. Dependencies/integration: constrains which code paths in `carl9170.h` and the object list are compiled. Risks/study notes: `CARL9170_HWRNG` is intentionally discouraged because USB transport can expose output; `CARL9170_WPC` is unusual in depending on `INPUT = y || INPUT = CARL9170`.
