# Research: sources/bpf-next/drivers/scsi/isci/unsolicited_frame_control.h

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/isci/unsolicited_frame_control.h`
- Purpose: type definitions and sizing macros for unsolicited-frame handling.
- Important symbols: `struct scu_unsolicited_frame_header`, `enum unsolicited_frame_state`, `struct sci_unsolicited_frame`, `struct sci_unsolicited_frame_control`, and size macros `SCI_UFI_BUF_SIZE`, `SCI_UFI_HDR_SIZE`, `SCI_UFI_TOTAL_SIZE`.
- Dependencies: includes `isci.h`; uses DMA address types and SCU constants to define buffer/header/address-table layout.
- Integration role: documents the software model corresponding to hardware DMA format: per-frame header metadata, payload buffer pointers, a 64-bit address table, and a software copy of the UF queue get pointer.
- Risks: the header uses bitfields for hardware-defined layout, so compiler/layout assumptions matter; comments note strict alignment requirements that callers must satisfy via the DMA allocation strategy.
- Study notes: `SCU_UNSOLICITED_FRAME_HEADER_DATA_DWORDS` is 15 because the first dword is reserved for hardware attributes; released vs empty frame state distinction is central to ordered reclamation.
