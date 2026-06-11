# Research: sources/bpf-next/drivers/scsi/atp870u.h

Source group: `group-003180-a59c6526dedd`
Grouped report: `Docs/researches/groups/group-003180-a59c6526dedd_research.md`

## `sources/bpf-next/drivers/scsi/atp870u.h`
Purpose: private driver header defining queue sizes, PCI device IDs, and the controller state block shared across the driver.

Important symbols/configuration:
- Queue/limits: `qcnt=32`, `ATP870U_SCATTER=128`, `ATP870U_MAX_SECTORS=128`, `MAX_SCSI_ID=16`.
- Chip IDs: `ATP885_DEVID`, `ATP880_DEVID1`, `ATP880_DEVID2`.
- `struct atp_unit`: top-level adapter state with base/io/pci ports, per-channel queue state, negotiation maps, target tables, and PCI/SCSI host backpointers.
- Nested `struct atp_id`: per-target transfer state, including `prd_table`, `prd_bus`, moving `prdaddr`, `last_len`, `tran_len`, `dirct`, and `curr_req`.

Dependencies:
- Kernel scalar types and DMA address type.
- Forward use of SCSI/PCI structs is satisfied by C file include order rather than this header alone.

Integration role:
- `hostdata`/`shost_priv()` payload for the SCSI host.
- Encodes the full runtime model: 2 channels, 16 targets each, circular pending queues, one active request per target.

Risks:
- Layout is tightly coupled to old driver logic and magic dimensions.
- State is mostly byte/bitfield-by-convention, not type-safe.
- `prdaddr` is mutable runtime state distinct from `prd_bus`; readers must not confuse base vs current DMA pointer.

Study notes:
- Read this header first to understand every array index in `atp870u.c`.
- The key mental model is per-channel scheduler state plus per-target DMA/request state.
