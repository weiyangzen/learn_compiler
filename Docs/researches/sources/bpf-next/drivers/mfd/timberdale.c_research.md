# Research: sources/bpf-next/drivers/mfd/timberdale.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/timberdale.c`
**Purpose:** PCI MFD driver for the Timberdale FPGA card, decoding FPGA firmware/config, enabling MSI-X, and enumerating a large set of child devices across PCI BARs with platform data for I2C/SPI/GPIO/DMA/video/radio/Ethernet/SDHCI. **Key symbols:** many static resource tables and `mfd_cell` arrays per hardware config, `fw_ver` sysfs attribute, `timb_probe()` / `timb_remove()`. **Dependencies/integration:** probe reads control registers from a dedicated subregion, selects SPI width and child mix from firmware config bits, patches IRQ vectors into board info, then calls `mfd_add_devices()` against BAR resources. **Risks/study notes:** this is heavily board-specific and mutable at runtime: static board-info/platform-data structures are rewritten during probe; error unwinding is manual; firmware major/minor gating is strict and blocks unsupported bitstreams.
