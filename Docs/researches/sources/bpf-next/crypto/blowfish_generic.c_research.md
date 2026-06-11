# Research: sources/bpf-next/crypto/blowfish_generic.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/blowfish_generic.c`
- Registers the `blowfish` block cipher as `blowfish-generic` using the shared `struct bf_ctx` and `blowfish_setkey()`. `bf_encrypt()`/`bf_decrypt()` are straightforward ECB single-block transforms with big-endian block marshaling through `get_unaligned_be32()`/`put_unaligned_be32()`.
- This file is the actual Crypto API cipher frontend for Blowfish. Risks/study notes: only single-block primitives live here, mode composition is external, and decryption relies on reversed P-array traversal rather than separate decryption subkeys.
