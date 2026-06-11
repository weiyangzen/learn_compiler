# Research: sources/bpf-next/drivers/scsi/sun3_scsi.c

Source group: `group-003281-94c49fdd3b8f`
Grouped report: `Docs/researches/groups/group-003281-94c49fdd3b8f_research.md`

## `sources/bpf-next/drivers/scsi/sun3_scsi.c`
Purpose: Sun3 NCR5380 frontend with Sun3-specific DMA plumbing, supporting both onboard and VME variants through conditional compilation around the same source body.

Important symbols/configuration: NCR5380 generic core is customized by preprocessor hooks (`NCR5380_read/write`, queue/reset/abort callbacks, DMA hooks) before including `NCR5380.h` and `NCR5380.c`. Module params `setup_can_queue`, `setup_cmd_per_lun`, `setup_sg_tablesize`, and `setup_hostid` override `sun3_scsi_template`.

Dependencies/integration: depends on m68k Sun3 I/O/DVMA APIs, platform resources, and the generic NCR5380 core. The platform probe maps controller registers, optionally allocates DVMA UDC state, initializes `NCR5380_hostdata`, requests IRQ, then registers/scans the host.

DMA notes: `sun3scsi_dma_setup()` maps buffers into DVMA/VME space and programs either VME DMA registers or the onboard UDC plus FIFO. `sun3scsi_dma_xfer_len()` suppresses DMA for short transfers or passthrough requests. `sun3scsi_dma_finish()` reconstructs residual data, including odd trailing bytes left in hardware FIFOs.

Risks: several DMA globals (`dregs`, `udc_regs`, `sun3_dma_orig_addr`, `last_residual`) are file-static rather than per-host, which matches the comment that multiple VME boards are not yet supported. Error handling is old-style and hardware-specific; FIFO drain and residual-byte fixups are fragile.

Study notes: the key architectural trick is source-level specialization of the NCR5380 core through macros. To understand behavior, read the macro block first, then DMA helpers, then probe/remove.
