# Research: sources/bpf-next/arch/mips/pci/pci-alchemy.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/pci-alchemy.c`
- Purpose: full Alchemy Au1x00 PCI host controller driver, including config access, resource/controller registration, suspend/resume, and board hooks.
- Key symbols/config: `alchemy_pci_context` stores controller state, wired TLB config-window machinery, saved PM registers, and board callbacks. `config_access()` uses a wired TLB entry over `pci_cfg_vm` plus optional board-specific IDSEL assertion. Default IO/MEM resources are `alchemy_pci_def_*res`.
- Dependencies/integration: platform driver `"alchemy-pci"` consumes `struct alchemy_pci_platdata`, clock resources, PCI controller registration, `syscore` suspend/resume, and MIPS TLB manipulation helpers.
- Risks/study notes: the wired-TLB config-space mapping is the defining complexity here; resume must recreate it because firmware may wipe wired entries. Board hooks (`board_map_irq`, `board_pci_idsel`) are required to understand actual hardware routing.
