# Research: sources/bpf-next/drivers/scsi/fnic/fnic_io.h

Source group: `group-003203-8801868c67e1`
Grouped report: `Docs/researches/groups/group-003203-8801868c67e1_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_io.h`
Purpose: defines SCSI/FCP I/O request metadata and scatter-gather list layouts used by the copy work queues.

- Important symbols: `host_sg_desc` is the firmware-facing SGL element; `fnic_dflt_sgl_list` and `fnic_sgl_list` provide fixed-size slab objects; `fnic_io_req` tracks one outstanding SCSI command, including DMA addresses, port ID, completions for abort/device reset, tag, and `scsi_cmnd *`.
- Configuration/constants: two SGL cache sizes (`FNIC_DFLT_SG_DESC_CNT = 32`, `FNIC_MAX_SG_DESC_CNT = 256`) and alignment requirement `FNIC_SG_DESC_ALIGN = 16`.
- Dependencies: includes FC FCP definitions and `fnic_fdls.h`, so each I/O request can point back to the initiating iport and target port.
- Integration role: this struct is the core per-command state shared between queue submission, completion, abort, reset, and cleanup paths in `fnic_scsi.c`.
- Risks: `fnic_io_req` has multiple asynchronous completion pointers (`abts_done`, `dr_done`) and mutable ownership of `sc`; correctness depends on tight state transitions in the copy-WQ lock domain.
- Study notes: pairing fields matter: `sgl_list` vs `sgl_list_alloc` handle alignment-adjusted frees, and `sense_buf_pa`/`sgl_list_pa` explain the separate DMA unmap steps in completion/cleanup.
