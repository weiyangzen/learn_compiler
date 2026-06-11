# Research: sources/bpf-next/lib/crypto/arm/sha512-armv4.pl

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm/sha512-armv4.pl`
- Purpose: Perl generator for arm32 SHA-512 scalar and NEON implementations.
- Important symbols: `BODY_00_15()` emits the 64-bit scalar round in split hi/lo registers; `NEON_00_15()` and `NEON_16_79()` emit 64-bit NEON vectorized rounds; `WORD64` and `LO`/`HI` macros abstract endian word layout.
- Dependencies/config: adapts to `__KERNEL__`, `__ARM_ARCH__`, `__ARM_MAX_ARCH__`, `__ARMEL__`, and optional `OPENSSL_armcap_P`.
- Integration role: generated source provider for arm32 SHA-512 optimized backends.
- Risks: 64-bit arithmetic is manually decomposed across 32-bit registers in the scalar path, which is correctness-sensitive. Endian/layout handling is subtle and directly tied to caller expectations for state representation.
- Study notes: this file explicitly documents a historical ABI change: callers now store 64-bit state in native byte order, not an earlier mixed-dword convention.
