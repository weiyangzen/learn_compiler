# Research: sources/bpf-next/arch/sh/drivers/pci/ops-sh4.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/ops-sh4.c`
Purpose: generic SH-4/SH-4A type-1 config-space accessor implementation. Key symbols: `CONFIG_CMD`, `sh4_pci_read()`, `sh4_pci_write()`, `sh4_pci_ops`, weak `pci_fixup_pcic()`. Dependencies/integration: serialized by global `pci_config_lock` and uses `SH4_PCIPAR/PCIPDR` indirection. Risks/study notes: write path performs read-modify-write for 8/16-bit accesses because hardware only exposes 32-bit config data.
