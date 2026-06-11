# Research: sources/bpf-next/arch/mips/pci/ops-bcm63xx.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/ops-bcm63xx.c`
- Purpose: BCM63xx PCI/CardBus/PCIe config-space access backends.
- Key symbols/config: `postprocess_read()`/`preprocess_write()` implement subword extraction/update from 32-bit config cycles. `bcm63xx_setup_cfg_access()` programs MPI config-cycle registers. `bcm63xx_pci_ops` handles host PCI, `bcm63xx_cb_ops` emulates a fake CardBus bridge under `CONFIG_CARDBUS`, and `bcm63xx_pcie_ops` handles on-chip PCIe config accesses.
- Dependencies/integration: uses SoC-specific MPI/PCIe register helpers from `"pci-bcm63xx.h"`, platform globals like `pci_iospace_start`, and PCI fixup hooks for IO-window arbitration.
- Risks/study notes: the CardBus emulation is stateful (`fake_cb_bridge_regs`, assigned bus number, shared IO window) and much more than a normal config accessor. The 500us write delay and inability to observe completion are hardware quirks worth remembering.
