# Research: sources/bpf-next/lib/crypto/utils.c

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/utils.c`
- Purpose: core XOR utility implementation backing higher-level crypto helpers.
- Important symbols: `__crypto_xor(u8 *dst, const u8 *src1, const u8 *src2, unsigned int len)`; exported via `EXPORT_SYMBOL_GPL`.
- Dependencies/configuration: behavior is specialized by `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` and `CONFIG_64BIT`; uses `get_unaligned`/`put_unaligned`, `__ffs`, and raw typed loads/stores when alignment permits.
- Integration role: provides the primitive behind `crypto_xor()` / `crypto_xor_cpy()` per the comment, with alias-safe semantics for `dst` overlapping either source.
- Risks/study notes: the non-unaligned path computes a relative alignment and peels bytes until aligned, then uses wider loads/stores. Study the `relalign` logic carefully; it is the guard that makes the typed dereferences legal on strict-alignment targets.
