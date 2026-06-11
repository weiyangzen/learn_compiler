# Research: sources/bpf-next/arch/x86/um/shared/sysdep/stub-data.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/stub-data.h`
Purpose: defines per-architecture extra state stored in the UML seccomp/signal stub shared page. Important symbols: `struct stub_data_arch`, `STUB_SYNC_FS_BASE/GS_BASE` on x86_64, TLS array on i386. Integration role: bridge for deferred host thread-state synchronization when returning from stubs. Risks/study notes: layout is shared memory ABI between kernel and stub code.
