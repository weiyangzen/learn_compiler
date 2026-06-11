# Research: sources/bpf-next/drivers/scsi/sun_esp.c

Source group: `group-003281-94c49fdd3b8f`
Grouped report: `Docs/researches/groups/group-003281-94c49fdd3b8f_research.md`

## `sources/bpf-next/drivers/scsi/sun_esp.c`
Purpose: SBUS/Sparc frontend for NCR/Emulex ESP-family controllers, including classic `espdma` and HME/FAS variants.

Important symbols/configuration: `enum dvma_rev` classifies DMA engines; `sbus_esp_ops` exports the hardware operations expected by `esp_scsi`; helpers like `esp_get_scsi_id()`, `esp_get_differential()`, `esp_get_clock_params()`, and `esp_get_bursts()` derive runtime configuration from OF properties.

Dependencies/integration: depends on Open Firmware device tree, SBUS DMA APIs, platform devices, and `esp_scsi` core. Probe discovers the associated DMA device node, maps DMA and ESP registers, allocates the command block, requests IRQ, populates host properties, and registers with `scsi_esp_register()`.

Hardware adaptation notes: `sbus_esp_reset_dma()` and `sbus_esp_send_dma_cmd()` contain the main chip-family differences, especially for `dvmahme` and rev-specific burst/FIFO handling. DMA burst sizing and SBUS64 capability are negotiated from OF properties and platform capability helpers.

Risks: device behavior is highly revision-specific, with many branches on `dmarev` and `esp->rev`; mistakes in those conditionals can silently break DMA timing. OF parent/child relationships are assumed when locating the DMA companion device. Remove path must unmap both ESP and DMA register sets and release the reference obtained with `of_find_device_by_node()`.

Study notes: the useful reading sequence is probe path, property extraction helpers, then `sbus_esp_ops`. This file is mostly platform glue around the generic ESP engine.
