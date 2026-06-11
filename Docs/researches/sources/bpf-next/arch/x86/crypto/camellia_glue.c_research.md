# Research: sources/bpf-next/arch/x86/crypto/camellia_glue.c

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/camellia_glue.c`
Purpose: Core Camellia implementation and generic assembly glue: key schedule generation, S-box table definitions, scalar/2-way crypto registration, and shared helper exports.

Important symbols/configuration: Defines eight `camellia_sp*` S-box tables used by assembly. Key expansion is in `camellia_setup128`, `camellia_setup192`, `camellia_setup256`, with shared post-processing in `camellia_setup_tail`; `__camellia_setkey` is exported. `camellia_decrypt_cbc_2way` handles the 2-block CBC post-xor helper. Registers both cipher and skcipher ECB/CBC algorithms at priorities 200/300. `force` bypasses Pentium 4 blacklist.

Dependencies: `get_unaligned_be64`, `crypto_xor`, skcipher helpers, and the assembly symbols declared in `camellia.h`.

Integration role: Supplies the authoritative Camellia key schedule and baseline optimized algorithms; higher SIMD modules layer on top of this ABI and reuse its exports/tables.

Risks: Key schedule code is performance-critical and correctness-critical; `camellia_setup_tail` rewrites and absorbs subkeys in a non-obvious way. The 192-bit schedule is implemented by complementing the final 64 bits into a synthetic 256-bit key buffer, so studying that transformation is important.

Study notes: Read `__camellia_setkey` and the three setup functions before the assembly files; they explain why assembly accesses `key_table` in the patterns it does. `camellia_decrypt_cbc_2way` is also the clearest example of how the 2-way decrypt primitive orders its outputs.
