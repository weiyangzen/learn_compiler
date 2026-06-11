# Research: sources/bpf-next/arch/parisc/include/asm/futex.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/futex.h`
Implements futex atomic ops with a hashed lock array (`lws_lock_start`) plus `get_user`/`put_user`, since PA has no native cmpxchg. Integration is with futex syscalls and the light-weight syscall lock scheme noted in comments; the main risk is lock-hash contention and keeping the hash rule in sync with assembly LWS code.
