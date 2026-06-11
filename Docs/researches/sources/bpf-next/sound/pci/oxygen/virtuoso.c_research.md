# Research: sources/bpf-next/sound/pci/oxygen/virtuoso.c

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/virtuoso.c`
PCI front-end for Asus Xonar/Virtuoso cards. Its main role is subsystem-ID matching and delegating model selection to `get_xonar_pcm179x_model`, `get_xonar_cs43xx_model`, or `get_xonar_wm87x6_model`, then handing off probe to `oxygen_pci_probe`. Integration risk is mostly around ID coverage and broken-EEPROM fallback via `OXYGEN_PCI_SUBID_BROKEN_EEPROM`.
