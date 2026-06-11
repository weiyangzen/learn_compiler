# Research: sources/bpf-next/include/soc/fsl/dpaa2-io.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/dpaa2-io.h`
Public API for the DPAA2 DPIO service. Defines `struct dpaa2_io_desc`, `struct dpaa2_io_notification_ctx`, and prototypes for portal creation/destruction, IRQ handling, registration/rearm, pull/enqueue/release/acquire, result-store management, queue/buffer counts, and IRQ coalescing/adaptive tuning.

Dependencies are the DPAA2 FD/global headers and IRQ types. Integration role is the operational control plane for drivers using DPIO portals. Risks are CPU affinity semantics (`DPAA2_IO_ANY_CPU`), notification rearm correctness, and lifetime coupling between `dpaa2_io`, stores, and registered callbacks. Study note: this header is API-heavy; most behavior is contract rather than implementation detail.
