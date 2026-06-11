# Research: sources/bpf-next/crypto/blowfish_common.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/blowfish_common.c`
- Contains Blowfish shared constants and key schedule logic for generic/asm implementations. `bf_pbox`/`bf_sbox` embed the standard tables, `encrypt_block()` performs endian-agnostic raw round processing over two `u32`s, and exported `blowfish_setkey()` expands the user key into `struct bf_ctx` P/S boxes.
- Integration role is “common backend” for concrete cipher registrations elsewhere. Risks/study notes: `blowfish_setkey()` assumes valid nonzero `keylen` from higher layers, explicitly skips weak-key checks, and key expansion is expensive because it repeatedly re-encrypts zero blocks to derive all subkeys.
