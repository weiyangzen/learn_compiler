# Research: sources/bpf-next/lib/crypto/arm64/aes-ce-core.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/aes-ce-core.S`
- Purpose: low-level one-block AES helpers using ARMv8 AES instructions.
- Important symbols: `__aes_ce_encrypt`, `__aes_ce_decrypt`, `__aes_ce_sub`, and `__aes_ce_invert`.
- Dependencies/config: requires `.arch armv8-a+crypto`; consumes expanded round keys laid out as contiguous 16-byte round-key blocks.
- Integration role: these are the primitive block/key-schedule helpers used by `aes.h` and the higher-level mode wrappers.
- Risks: round-count handling is encoded by subtracting 2 then branching based on key size; this is compact but non-obvious. `__aes_ce_sub` uses `aese` on a zero block as an S-box primitive, so callers must understand that nonstandard use.
- Study notes: `__aes_ce_invert` is specifically for generating equivalent inverse-cipher round keys, not normal block decryption.
