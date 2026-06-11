# Research: sources/bpf-next/drivers/platform/raspberrypi/Kconfig

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/Kconfig`
- Purpose: Top-level Kconfig for Raspberry Pi VideoCore/VCHIQ platform support.
- Key symbols/config: `BCM_VIDEOCORE` gates the stack and depends on OF plus firmware support; `BCM2835_VCHIQ` enables the VCHIQ transport and implies `VCHIQ_CDEV`; nested `VCHIQ_CDEV` enables the userspace character device.
- Dependencies: `HAS_DMA`; optionally `RASPBERRYPI_FIRMWARE`.
- Integration role: controls whether the core bus/transport, char device, and MMAL subdirectory are compiled.
- Study notes: `source "drivers/platform/raspberrypi/vchiq-mmal/Kconfig"` makes MMAL an additive layer on top of VCHIQ.
