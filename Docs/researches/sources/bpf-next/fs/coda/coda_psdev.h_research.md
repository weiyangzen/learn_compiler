# Research: sources/bpf-next/fs/coda/coda_psdev.h

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/coda/coda_psdev.h`
Purpose: interface between kernel Coda filesystem code and the Venus userspace cache manager.
Key symbols: `CODA_PSDEV_MAJOR`, `MAX_CODADEVS`, request struct `upc_req`, communication channel `venus_comm`, `coda_vcp`, and the full set of Venus upcall/downcall prototypes.
Dependencies/integration: this is the protocol boundary for lookup/open/create/access/fsync/statfs/access-intent and downcall invalidation.
Risks/study notes: request sizing/comments show a constrained message ABI; `venus_comm` serializes pending/processing requests with waitqueues and mutexes, so it is the place to study userspace interaction semantics.
