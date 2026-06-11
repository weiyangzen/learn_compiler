# Research: sources/bpf-next/include/linux/platform_data/usb-ehci-orion.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/usb-ehci-orion.h`
Purpose: Orion EHCI PHY-version tagging. Key symbols: `enum orion_ehci_phy_ver` and `struct orion_ehci_data { phy_version; }`. Integration role is selecting PHY handling variant for the EHCI controller. Risks/study: enum includes `NA`, so callers may explicitly signal no PHY support.
