# Research: sources/bpf-next/crypto/cbc.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/cbc.c`
- Implements the `cbc` lskcipher template by wrapping an underlying block cipher with CBC chaining for both in-place and out-of-place paths. `crypto_cbc_encrypt_*()` XOR plaintext with IV/previous ciphertext, decrypt paths restore prior ciphertext as the next IV, and `crypto_cbc_create()` rejects non-power-of-two block sizes or child algorithms with internal state.
- Integration is through template instantiation (`cbc(<cipher>)`) in the lskcipher framework. Risks/study notes: partial trailing bytes are only tolerated when not marked `CRYPTO_LSKCIPHER_FLAG_FINAL`, in-place decrypt walks backward to preserve chaining state, and correctness depends on the child being a stateless block primitive.
