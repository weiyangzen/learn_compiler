# Research: sources/bpf-next/crypto/cast6_generic.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/cast6_generic.c`
- Generic CAST-256/CAST6 implementation: uses shared CAST S-boxes, local round constants `Tm`/`Tr`, key expansion via `W()`, and quad-round encrypt/decrypt via `Q()`/`QBAR()`. Exports `__cast6_setkey()`, `cast6_setkey()`, `__cast6_encrypt()`, and `__cast6_decrypt()`, then registers `cast6-generic`.
- Its role is the software CAST6 block cipher provider. Risks/study notes: key length must be 32-bit aligned, encryption/decryption are symmetric only through carefully ordered `Q`/`QBAR` application, and maintenance requires tracking the spec’s “forward/reverse octave” terminology against the code’s state layout.
