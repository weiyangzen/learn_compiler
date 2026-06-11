# Research: sources/bpf-next/crypto/serpent_generic.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/serpent_generic.c`
Purpose: generic Serpent block cipher implementation with exported library-style helpers. Important symbols: `__serpent_setkey()` expands and S-boxes the key schedule, `__serpent_encrypt()` and `__serpent_decrypt()` execute 32 rounds via macroized S-box/linear transforms, and thin `serpent_{setkey,encrypt,decrypt}` wrappers connect to the Crypto API. Dependencies: `crypto/serpent.h`, unaligned little-endian accessors, and cipher registration. Integration role: base Serpent primitive, also exporting helpers for reuse by optimized or mode code. Risks/study notes: extreme macro density and historic compiler misoptimization concerns are explicitly documented; `__serpent_setkey_sbox()` is forced out-of-line to stabilize codegen.
