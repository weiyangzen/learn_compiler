# Research: sources/bpf-next/include/soc/fsl/qman.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/qman.h`
Very large public QMan API and hardware-format header. It defines portal interrupt sources, frame descriptors (`struct qm_fd`), SG entries, dequeue/message ring entries, FQD/CGR structures and helpers, frame queue/congestion group objects, callback types, volatile dequeue encodings, query result layouts, and a broad set of management APIs for portals, FQs, pools, CGRs, probe state, and IRQ coalescing.

Integration role is the central software interface to QMan portals and scheduling/queueing hardware. Risks are substantial: mixed raw hardware formats and high-level stateful APIs, many bitfield-packed structures, config/state machine requirements on FQs, and CPU-affine portal rules. Study note: the long comments around FQ lifecycle and context stashing are essential to understanding correct usage.
