# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/Makefile

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/Makefile`
- Purpose: kbuild object composition for WILC core and transport modules.
- Important symbols/configuration: `wilc1000-objs := cfg80211.o netdev.o mon.o hif.o wlan_cfg.o wlan.o`, with transport-specific composite modules `wilc1000-sdio.o` and `wilc1000-spi.o`.
- Integration role: shows the architectural split: cfg80211/netdev/HIF/monitor core plus bus-specific shims.
- Risks/study notes: object grouping makes `cfg80211.o` and `netdev.o` part of the always-built common core once `CONFIG_WILC1000` is enabled.
