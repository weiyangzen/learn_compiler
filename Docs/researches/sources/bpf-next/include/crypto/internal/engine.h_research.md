# Research: sources/bpf-next/include/crypto/internal/engine.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/engine.h`
Internal definition of `crypto_engine`, the queued hardware-request pump for crypto accelerators. It ties together a guarded `crypto_queue`, `kthread_worker`, current request tracking, retry semantics, and a device pointer. Integration role is common engine plumbing for hardware drivers; risks are queue locking, backlog ordering, and worker lifetime.
