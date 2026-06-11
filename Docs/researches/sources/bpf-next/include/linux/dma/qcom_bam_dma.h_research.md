# Research: sources/bpf-next/include/linux/dma/qcom_bam_dma.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/qcom_bam_dma.h`
Purpose: command-element format helpers for Qualcomm BAM DMA.

Important symbols: `struct bam_cmd_element`, `enum bam_command_type`, and helper inlines `bam_prep_ce_le32()` / `bam_prep_ce()`. Dependencies include endianness helpers from `<asm/byteorder.h>`.

Integration role: callers fill BAM command elements for register read/write operations with correct little-endian encoding, command placement, and default full mask. Risks: only 24 bits of address are encoded into `cmd_and_addr`, and the helpers always set `mask` to all ones.

Study notes: the inline helpers are the main implementation logic visible here and define the on-wire/descriptor layout.
