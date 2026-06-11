# Research: sources/bpf-next/arch/parisc/include/asm/superio.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/superio.h`
Purpose: constants and struct definitions for National Semiconductor SuperIO support on PA-RISC.

Important symbols/configuration:
- PCI config offsets like `SIO_ACPIBAR`, `SIO_SP1BAR`, `CFG_IR_*`.
- IRQ line assignments (`USB_IRQ`, `SP1_IRQ`, etc.).
- `struct superio_device` records BARs, IRQ enable state, and backing PCI functions.
- `is_superio_device(x)` matches NS vendor/device IDs.
- Function-number constants `SUPERIO_IDE_FN`, `SUPERIO_LIO_FN`, `SUPERIO_USB_FN`.

Dependencies/integration:
- Depends on PCI types/IDs (`struct pci_dev`, PCI vendor/device macros).
- `superio_fixup_irq()` is exported for IOSAPIC-side integration.

Risks/study notes:
- Header assumes specific multifunction device layout.
- `is_superio_device()` encodes a narrow supported device set; unsupported NS variants will be ignored.
