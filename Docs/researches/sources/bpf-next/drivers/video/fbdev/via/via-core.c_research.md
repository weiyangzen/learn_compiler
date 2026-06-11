# Research: sources/bpf-next/drivers/video/fbdev/via/via-core.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via-core.c`
Purpose: PCI/core driver entry point for VIA fbdev multifunction hardware: MMIO mapping, interrupt masking, optional DMA engine support, subdevice creation, PM hook orchestration, and driver registration. Important symbols: `global_dev`, MMIO helpers, `viafb_irq_enable/disable()`, VX855 DMA path guarded by `CONFIG_VIDEO_VIA_CAMERA`, framebuffer-size detection in `viafb_get_fb_size_from_pci()`, `via_pci_probe/remove()`, and `via_pci_table`. Dependencies/integration: owns `struct viafb_dev`, registers `viafb-gpio` and `viafb-i2c` platform subdevices, then calls `via_fb_pci_probe()` in `viafbdev.c`; exports IRQ/PM/DMA helpers to subdrivers. Risks/study notes: framebuffer size detection scans separate PCI functions with chipset-specific config offsets; failures degrade hard. DMA code is VX855-only and depends on shared IRQ registration discipline plus a fixed post-completion `msleep(1)` workaround.
