# Research: sources/bpf-next/drivers/firmware/efi/libstub/pci.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/pci.c`
- Purpose: disable bus mastering on PCI bridges during early boot when requested, to reduce DMA risks before the OS is fully in control.
- Important symbols/config: `efi_pci_disable_bridge_busmaster()`.
- Dependencies: EFI PCI I/O protocol, PCI config register offsets/classes, handle iteration helpers.
- Integration role: invoked from `efi_exit_boot_services()` path when `efi_disable_pci_dma` is enabled.
- Risks/study notes: deliberately skips bus 0 devices and VGA controllers to preserve framebuffer access; disconnects controllers before disabling bridge bus mastering.
