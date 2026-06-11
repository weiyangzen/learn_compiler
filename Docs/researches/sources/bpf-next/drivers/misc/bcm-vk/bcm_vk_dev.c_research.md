# Research: sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_dev.c

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_dev.c`
Purpose: PCI probe/remove/shutdown path, firmware autoload/reset orchestration, interrupt setup, miscdevice/ioctl/mmap registration, alert handling, and high-level card synchronization for Broadcom VK.
Important symbols: `bcm_vk_probe()` allocates the device, maps BARs, allocates MSI/MSI-X vectors, registers IRQs/miscdevice/workqueue, initializes messaging, tty, panic notifier, and optional autoload; `bcm_vk_load_image_by_type()` implements staged boot image transfer for Boot1/Boot2; `bcm_vk_reset()` / `bcm_vk_trigger_reset()` coordinate host-side shutdown and reset doorbells.
Dependencies: PCI, DMA-coherent buffers, firmware loader, notifier chain, message-layer hooks from other VK files, and the BAR layout defined in the header.
Integration role: top-level device manager for the whole VK subsystem, coordinating firmware bring-up, communication readiness, and userspace access.
Risks: boot/reset logic is tightly coupled to firmware state bits and BAR-side handshakes; error paths mix legacy `pci_disable_msix/pci_disable_msi` with `pci_free_irq_vectors`; autoload is asynchronous, so user-visible availability depends on workqueue progress; reset kills user processes by PID when access is revoked.
Study notes: boot image selection depends on PCI device/revision via `image_tab`; Boot2 download can stream firmware in chunks using BAR1 DMA buffer notification; card info and peer logs are pulled from BAR2 after firmware marks the message queue ready.
