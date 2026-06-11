# Research: sources/bpf-next/drivers/tee/optee/optee_private.h

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/optee/optee_private.h`
- Purpose/integration: Internal driver umbrella header; defines `struct optee`, transport-specific substructures, call queue, notification state, supplicant state, revision info, ops vtable, and shared helper prototypes.
- Key symbols/risks/study notes: `struct optee_ops` abstracts SMC vs FF-A; `struct optee_call_queue`, `optee_notif`, and `optee_supp` capture concurrency-sensitive state; inline helpers convert value params and register pairs. This is the structural map for the whole OP-TEE driver, so most implementation files are coupled through it.
