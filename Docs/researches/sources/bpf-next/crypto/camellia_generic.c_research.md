# Research: sources/bpf-next/crypto/camellia_generic.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/camellia_generic.c`
- Full generic Camellia block cipher implementation: S-box tables, key schedule generation for 128/192/256-bit keys (`camellia_setup128/192/256()`), Feistel/FL macros, and single-block encrypt/decrypt routines registered as `camellia-generic`. `camellia_ctx` caches `key_length` plus the precomputed `key_table`.
- Integration role is the software fallback/reference cipher for the Crypto API. Risks/study notes: the code is macro-heavy and table-driven, 192-bit keys are expanded by complementing the high half per spec, and correctness auditing should focus on subkey indexing (`SUBKEY_*`) and the whitening/word-swap conventions at function boundaries.
