# Research: sources/bpf-next/lib/xxhash.c

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xxhash.c`
- Purpose: kernel implementation of xxHash32/xxHash64, both one-shot and incremental 64-bit stateful APIs.
- Important symbols: `xxh32()`, `xxh64()`, `xxh64_reset()`, `xxh64_update()`, `xxh64_digest()`, with internal round helpers `xxh32_round()`, `xxh64_round()`, `xxh64_merge_round()`.
- Dependencies/config: uses unaligned little-endian loads via `get_unaligned_le32/64`, kernel integer types, and exports symbols for module consumers. `XXH_CPU_LITTLE_ENDIAN` is defined but this file mostly normalizes reads explicitly.
- Integration role: fast non-cryptographic hashing primitive for kernel subsystems that need stable high-speed hashing rather than security properties.
- Risks: not cryptographic; misuse for adversarial inputs would be wrong. Incremental API rejects `NULL` input only in `xxh64_update()`, so callers manage lifecycle and state validity. Endianness is normalized through little-endian reads, which matters for ABI compatibility.
- Study notes: one-shot and digest paths mirror each other closely. The stateful API buffers partial 32-byte stripes in `mem64` until enough input arrives.
