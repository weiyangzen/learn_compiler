# Research: sources/bpf-next/arch/x86/crypto/camellia.h

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/camellia.h`
Purpose: Shared Camellia definitions and assembler prototypes.

Important symbols/configuration: Defines key/block sizes, `CAMELLIA_TABLE_BYTE_LEN`, and `CAMELLIA_PARALLEL_BLOCKS` = 2. `struct camellia_ctx` holds the expanded `key_table` plus `key_length`. It declares scalar, 2-way, 16-way, and CBC helper entry points, and provides inline wrappers around xor/non-xor encrypt assembly symbols.

Dependencies: `crypto/b128ops.h`, `linux/crypto.h`, `linux/kernel.h`.

Integration role: ABI boundary between Camellia assembly and C glue. The inline wrappers hide the `bool xor` parameter used by assembly.

Risks: The context layout is baked into multiple assembly files; any change here is ABI-sensitive. The header exposes only 16-way AES-NI functions, while 32-way AVX2 functions are declared privately in glue.

Study notes: This is the canonical map of Camellia backend entry points and context structure.
