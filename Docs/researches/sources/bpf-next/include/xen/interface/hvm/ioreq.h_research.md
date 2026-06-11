# Research: sources/bpf-next/include/xen/interface/hvm/ioreq.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/hvm/ioreq.h`
Purpose: shared I/O-request format used between HVM VM-exit handling and a device model. Key symbols are `IOREQ_{READ,WRITE}`, `STATE_IOREQ_*`, `IOREQ_TYPE_*`, and `struct ioreq` with packed bitfields for state, direction, pointer-data mode, and request type; integration role is low-level emulated I/O dispatch, including PCI config accesses encoded in `addr`. Risks/study notes: bitfield layout is compiler/ABI sensitive, the state machine is implicit rather than enforced, and consumers must honor the documented PCI config address packing.
