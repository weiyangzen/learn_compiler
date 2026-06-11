# Research: sources/bpf-next/fs/coda/upcall.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/coda/upcall.c`
Purpose: implements the Venus RPC client side plus cache-invalidation downcalls. Important symbols: `alloc_upcall()`, `coda_upcall()`, the many `venus_*` helpers, signal masking helpers, `coda_waitfor_upcall()`, and `coda_downcall()` for invalidation events like `CODA_FLUSH`, `CODA_ZAPDIR`, `CODA_PURGEFID`, `CODA_REPLACE`. Dependencies are the psdev transport queues, Coda on-wire structs/unions, inode/cache helpers, and Linux signal/waitqueue machinery. Integration role: central control plane between VFS-facing Coda code and userspace Venus; risks/study notes include mixed sync/async request ownership rules, special interruptibility policy for close/store/access-intent operations, string payload packing/alignment in RPC marshaling, and downcall-driven inode/dcache invalidation that is lock-sensitive.
