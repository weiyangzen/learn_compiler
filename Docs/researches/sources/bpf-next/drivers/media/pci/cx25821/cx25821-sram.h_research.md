# Research: sources/bpf-next/drivers/media/pci/cx25821/cx25821-sram.h

Source group: `group-002161-81f1565a5527`
Grouped report: `Docs/researches/groups/group-002161-81f1565a5527_research.md`

## `sources/bpf-next/drivers/media/pci/cx25821/cx25821-sram.h`
Purpose: SRAM layout definition for DMA command areas, IQ/CDT tables, and fixed cluster buffers in RX/TX SRAM. Important symbols: per-channel `*_CMDS`, `*_IQ`, `*_CDT`, `*_CLUSTER_*` offsets, cluster sizes, and byte-to-word conversion macros. Dependencies/integration: consumed by the core SRAM channel table and setup helpers to build valid DMA state in on-chip SRAM. Risks/study: hard-coded offsets must stay internally consistent; this file is effectively part of the hardware programming ABI for the RISC engine.
