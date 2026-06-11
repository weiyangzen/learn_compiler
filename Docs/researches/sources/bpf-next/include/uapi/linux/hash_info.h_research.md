# Research: sources/bpf-next/include/uapi/linux/hash_info.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hash_info.h`
Purpose: Enumerates kernel-known hash algorithms for UAPI consumers.
Important symbols: `enum hash_algo` from `HASH_ALGO_MD4` through SHA-3 and Streebog variants, ending in `HASH_ALGO__LAST`.
Dependencies/integration: Standalone enum header used where algorithms are represented numerically across kernel/userspace boundaries.
Risks/study notes: Enum order is ABI-relevant if values are serialized; additions must append to preserve compatibility.
