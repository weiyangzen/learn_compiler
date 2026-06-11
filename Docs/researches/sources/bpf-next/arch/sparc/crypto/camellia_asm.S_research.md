# Research: sources/bpf-next/arch/sparc/crypto/camellia_asm.S

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/crypto/camellia_asm.S`
Purpose: VIS/crypto-opcode-heavy SPARC64 Camellia implementation and key schedule. Important symbols: `camellia_sparc64_key_expand`, `camellia_sparc64_crypt`, `camellia_sparc64_load_keys`, ECB/CBC encrypt/decrypt entry points for 3- and 4-grand-round variants, `SIGMA` constants, `ROTL128` macro, `CAMELLIA_*` macro families. Dependencies: opcode/assembler macros from `<asm/opcodes.h>` and `<asm/visasm.h>`, calling conventions expected by glue C. Integration role: performance-critical backend for single-block and bulk Camellia operations. Risks/study notes: highly layout-sensitive register choreography; 128-bit keys use 3-grand-round path, longer keys use 4-grand-round path and more table material. Any ABI mismatch with glue code will be catastrophic.
