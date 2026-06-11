# Research: sources/bpf-next/drivers/mtd/maps/scx200_docflash.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/maps/scx200_docflash.c`
- Purpose: National Semiconductor SCx200 DOCCS flash map driver with either auto-probed existing mapping or driver-programmed mapping.
- Key symbols/config: module params `probe`, `size`, `width`, and `flashtype`; `docmem` tracks the reserved memory resource; `partition_info[]` builds boot/BIOS/filesystem regions, with the last two partition boundaries derived from probed flash size.
- Dependencies/integration/risk: depends on SCx200 config-block helpers (`scx200_cb_present`, `scx200_cb_base`, DOCCS/PMR registers), PCI config access, and generic map probing. Major risk: in the non-`probe` path, `pci_dev_put(bridge)` is called before later `pci_write_config_dword()` calls still use `bridge`, which is a clear lifetime bug in the visible code.
