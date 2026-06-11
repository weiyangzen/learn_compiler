# Research: sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_pci.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_pci.c`
Purpose: central dispatcher for CS5536 virtual PCI config reads/writes. It defines function-number enums and `vsm_conf_write[]`/`vsm_conf_read[]` tables mapping PCI functions to per-device handlers like `pci_ohci_*`, validates function/reg alignment in `cs5536_pci_conf_{read4,write4}()`, and returns `0xffffffff` for reads past `0x100`. Integration role is glue between generic PCI config operations and CS5536 device-specific MSR emulation; study note: behavior is intentionally 32-bit and aligned-only.
