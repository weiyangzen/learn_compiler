# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf.h

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf.h`
- Purpose: VF device-private definitions for command queues, pending queues, mailbox state, and MSI-X affinity.
- Important symbols: `struct otx_cptvf`, command queue structs, pending queue container, worker/tasklet structs, mailbox API prototypes.
- Dependencies: request-manager header plus common mailbox/type definitions.
- Integration role: central VF runtime state used by probe, request submission, IRQ handlers, and crypto algorithms.
- Risks: only one queue per VF is compiled in (`OTX_CPT_NUM_QS_PER_VF 1`), so scaling assumptions in some loops are future-proofing rather than current behavior.
