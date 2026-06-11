# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-scb.h

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-scb.h`
- Purpose: defines the cx18 firmware shared-memory ABI: interrupt bit assignments, SCB reserved address range, MDL entry format, and the full `struct cx18_scb` memory layout.
- Important symbols: `IRQ_*` constants split SW1 vs SW2 semantics; `SCB_OFFSET` and `SCB_RESERVED_SIZE`; `struct cx18_mdl_ent` with `{ paddr, length }`; `struct cx18_scb` containing processor state blocks, mailbox objects, `cpu_mdl_ack`, and trailing flexible array `cpu_mdl[]`.
- Dependencies: includes `cx18-mailbox.h` for mailbox and MDL-ack types and relies on `CX18_MAX_STREAMS`/`CX18_MAX_MDL_ACKS`.
- Integration role: consumed by queue code to populate `cpu_mdl[]`, by SCB init to write offsets, and by firmware command paths that exchange mailbox/MDL data with the encoder cores.
- Risks: this is binary-layout-critical code. Padding, packing, field reordering, or constant drift would silently corrupt host/firmware interoperability.
- Study notes: the flexible array tail makes SCB both control structure and MDL table container; queue allocation code checks `SCB_RESERVED_SIZE` before consuming that space.
