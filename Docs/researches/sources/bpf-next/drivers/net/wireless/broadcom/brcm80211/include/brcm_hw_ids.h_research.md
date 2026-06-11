# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/brcm_hw_ids.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/brcm_hw_ids.h`
- Purpose: shared catalog of Broadcom/Cypress vendor IDs, chip IDs, and device IDs across buses.
- Key symbols: USB/PCI vendor IDs, large sets of `BRCM_CC_*_CHIP_ID`, USB/PCIe device IDs, and older `brcmsmac` IDs such as `BCM4313_D11N2G_ID`.
- Dependencies/integration: included by code that matches hardware identity at probe time or specializes behavior by chip family.
- Risks/study notes: this is pure constants, but it is effectively part of hardware support scope; duplicate-looking IDs with different naming reflect packaging/bus distinctions rather than aliases guaranteed to be interchangeable.
