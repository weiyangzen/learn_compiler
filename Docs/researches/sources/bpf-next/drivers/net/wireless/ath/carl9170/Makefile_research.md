# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/Makefile

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/Makefile`
Purpose: object composition for the `carl9170` module. Important symbols/config: always builds `main usb cmd mac phy led fw tx rx`, conditionally adds `debug.o` under `CONFIG_CARL9170_DEBUGFS`, and emits `carl9170.o` when `CONFIG_CARL9170` is enabled. Dependencies/integration: mirrors the Kconfig feature split; absence of separate `hwrng.o` suggests RNG support lives inside another compiled unit. Risks/study notes: when tracing symbol ownership, this file is the quickest map of driver subsystems that actually exist in this subset.
