# Research: sources/bpf-next/include/uapi/linux/futex.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/futex.h`
- Purpose: futex and futex2 UAPI constants, vector-wait struct, robust-list ABI, waiter/owner bits, and encoded wake-op macros.
- Important symbols: classic ops `FUTEX_WAIT`..`FUTEX_LOCK_PI2`, private/realtime flags, futex2 flags (`FUTEX2_SIZE_*`, `NUMA`, `PRIVATE`), `struct futex_waitv`, `robust_list`, `robust_list_head`, owner/waiter bits, `FUTEX_BITSET_MATCH_ANY`, and `FUTEX_OP(...)`.
- Dependencies/integration/risk: core synchronization ABI over `<linux/compiler.h>` and `<linux/types.h>`; robust-list layout is explicitly frozen and coordinated with glibc. Risk is semantic complexity: some flag fields are bitfields-in-disguise rather than independent booleans.
