# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/rf_common.h

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/rf_common.h`
Purpose: public RF6052 helper declarations.

Important symbols/configuration: exports bandwidth, CCK TX power, and OFDM TX power setters.

Dependencies/integration: used by shared PHY code and the PCI variant.

Risks/study notes: small header, but these functions are central to channel/bandwidth/power transitions.
