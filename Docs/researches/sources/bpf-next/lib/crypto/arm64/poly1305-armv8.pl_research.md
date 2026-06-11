# Research: sources/bpf-next/lib/crypto/arm64/poly1305-armv8.pl

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/poly1305-armv8.pl`
- Purpose: Perl generator for arm64 Poly1305 scalar and NEON implementations, plus initialization and emit helpers.
- Important symbols: generated `poly1305_init`, `poly1305_blocks`, `poly1305_emit`, `poly1305_mult`, `poly1305_splat`, and `poly1305_blocks_neon`; the state can be stored either in base-2^64 or base-2^26 form, tracked by a flag field.
- Dependencies/config: adapts to `__KERNEL__`, endianness, and optional `OPENSSL_armcap_P`; NEON path uses PAC/AUT instructions and preserves callee-saved SIMD registers.
- Integration role: provides the arch transform and finalization routines wrapped by `poly1305.h`.
- Risks: mixed-radix state conversion is subtle; the NEON path precomputes powers of `r` lazily into the context and depends on sentinel values. Length thresholds and odd-block handling are intertwined with radix conversion.
- Study notes: the file’s big idea is switching between compact base-2^64 scalar math and base-2^26 NEON-friendly vector math.
