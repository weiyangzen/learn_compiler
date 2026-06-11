# Research: sources/bpf-next/lib/crypto/arm64/aes-cipher-core.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/aes-cipher-core.S`
- Purpose: scalar table-based AES encrypt/decrypt core for ARM64 when AES instructions are unavailable.
- Important symbols: `__pair0/__pair1`, `__hround`, `fround`, `iround`, and `do_crypt`; exported as `__aes_arm64_encrypt` and `__aes_arm64_decrypt`.
- Dependencies/config: includes `<asm/cache.h>` and expects symbol tables such as `aes_enc_tab`, `aes_dec_tab`, and `crypto_aes_inv_sbox` to exist.
- Integration role: software fallback for single-block AES in `aes.h`.
- Risks: table lookups are data-dependent, so this is not instruction-constant like the CE path. Also tightly coupled to round-key and lookup-table layouts.
- Study notes: the macros carefully account for AArch64 indexed-load limitations from byte indices into 32-bit tables; that comment is central to understanding the load sequence.
