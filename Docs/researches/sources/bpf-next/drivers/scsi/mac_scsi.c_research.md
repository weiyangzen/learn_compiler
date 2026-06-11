# Research: sources/bpf-next/drivers/scsi/mac_scsi.c

Source group: `group-003230-c0143aa3a20e`
Grouped report: `Docs/researches/groups/group-003230-c0143aa3a20e_research.md`

## `sources/bpf-next/drivers/scsi/mac_scsi.c`
- Purpose: Macintosh platform wrapper around the generic NCR5380 SCSI core, with pseudo-DMA helpers that tolerate bus faults on 68k hardware.
- Important symbols/config: the preprocessor block maps NCR5380 core hooks (`NCR5380_*`) onto local implementations; `MOVE_BYTE`, `MOVE_WORD`, and `MOVE_16_WORDS` are fault-recovering asm primitives; `macscsi_pread()` / `macscsi_pwrite()` implement pseudo-DMA in 512-byte chunks; module parameters tune queue depth, SG size, host ID, pseudo-DMA threshold, and Toshiba timing quirks.
- Dependencies: included generic core sources `NCR5380.h` and `NCR5380.c`, Macintosh platform detection/config, MMIO helpers, and platform resources.
- Integration role: platform-specific transport layer that reuses the generic NCR5380 state machine but supplies register access, DMA policy, and probing logic.
- Risks: correctness depends heavily on complex inline asm fixup behavior; pseudo-DMA residual/error semantics are subtle because negative/zero return values encode fault uncertainty; behavior varies materially by model (`MAC_MODEL_IIFX`) and module parameters.
- Study notes: understand `macscsi_dma_xfer_len()` and the host flags passed to `NCR5380_init()` before diving into the asm helpers; that explains when the core uses pseudo-DMA versus byte-at-a-time transfers.
