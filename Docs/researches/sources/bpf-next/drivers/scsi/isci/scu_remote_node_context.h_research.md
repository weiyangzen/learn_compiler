# Research: sources/bpf-next/drivers/scsi/isci/scu_remote_node_context.h

Source group: `group-003215-9da22c39090b`
Grouped report: `Docs/researches/groups/group-003215-9da22c39090b_research.md`

## `sources/bpf-next/drivers/scsi/isci/scu_remote_node_context.h`
- Purpose: declares the hardware SRAM layout for SCU remote-node contexts.
- Important symbols: `struct ssp_remote_node_context` defines the bitfield-packed layout actually populated by `remote_node_context.c`; `struct stp_remote_node_context` is currently a placeholder; `union scu_remote_node_context` selects between them.
- Dependencies: consumed directly by `remote_node_context.c` when zeroing, filling, validating, and invalidating host-owned RNC tables.
- Integration role: this is effectively a hardware ABI definition; the software RNC object writes into arrays of this union before issuing SCU POST_RNC commands.
- Risks: extensive bitfields make compiler layout assumptions important. The code currently writes only the `ssp` view even for SATA cases, matching comments that STP target support is not implemented here. Any packing mismatch would corrupt hardware programming.
- Study notes: compare the comments in this file to `sci_remote_node_context_construct_buffer()` to see which fields the driver actively programs versus leaves zeroed.
