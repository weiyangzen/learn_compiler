# Research: sources/bpf-next/arch/x86/include/asm/sync_core.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/sync_core.h`
- Provides instruction-stream synchronization via `sync_core()`, `iret_to_self()`, and `sync_core_before_usermode()`.
- Integration is text patching and return-to-user correctness after code modification. Risk: semantics depend on PTI, `SERIALIZE` availability, and the fallback `iret` path, which intentionally trades performance for broad correctness.
