# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/Kconfig

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/Kconfig`
- Purpose: defines config options for legacy Intel `ipw2100`, `ipw2200`, and shared `libipw`.
- Key symbols/configuration: `IPW2100`, `IPW2200`, monitor/debug/QoS/radiotap/promiscuous options, plus `LIBIPW` and `LIBIPW_DEBUG`; dependencies include `PCI`, `CFG80211`, firmware loader, WEXT, crypto, and CRC32.
- Dependencies/integration: governs which old Intel drivers and the deprecated shared 802.11 stack are compiled; help text documents firmware requirements and recommends module builds due to firmware timing.
- Risks/study notes: this is explicitly legacy/deprecated territory; several options enlarge modules significantly or enable monitoring interfaces with changed runtime behavior.
