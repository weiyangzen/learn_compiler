# Research: sources/bpf-next/drivers/scsi/mesh.h

Source group: `group-003235-6a576da3deeb`
Grouped report: `Docs/researches/groups/group-003235-6a576da3deeb_research.md`

## `sources/bpf-next/drivers/scsi/mesh.h`

- Purpose: hardware/ABI definition header for the MESH controller and the per-command private payload used by `mesh.c`.
- Important symbols/configuration: `struct mesh_cmd_priv` stores residual/message/status per `scsi_cmnd`, accessed through `mesh_priv()`. `struct mesh_regs` is the MMIO register layout with 16-byte spacing/padding between byte-wide registers, so field order is hardware-significant.
- Hardware protocol definitions: the header defines sequence opcodes (`SEQ_*`), SCSI bus signal bits (`BS0_*`, `BS1_*`), decoded bus phases (`BP_*`), exception/error/interrupt bits (`EXC_*`, `ERR_*`, `INT_*`), and sync negotiation packing (`SYNC_OFF`, `SYNC_PER`, `SYNC_PARAMS`, `ASYNC_PARAMS`).
- Dependencies: assumes Linux SCSI types are available before inclusion because `mesh_priv()` references `struct scsi_cmnd`/`scsi_cmd_priv()`. MMIO users in `mesh.c` depend on this layout being exact.
- Integration role: this file is the contract between the driver logic and the chip; any register definition mistake would corrupt command sequencing, interrupt clearing, or DMA/data-phase control.
- Risks: the padded register struct is ABI-critical and architecture-sensitive; accidental packing/alignment changes would break hardware access. `ASYNC_PARAMS` is encoded as a literal magic value rather than via `SYNC_PARAMS()`, so readers need the surrounding comment to understand why.
- Study notes: read this alongside `mesh_start_cmd()`, `start_phase()`, and `phase_mismatch()` in `mesh.c`; those functions are effectively a software interpreter over these register bits.
