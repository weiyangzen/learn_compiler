# Research: sources/bpf-next/crypto/sm4.c

Source group: `group-000974-2dea4a2b47c4`
Grouped report: `Docs/researches/groups/group-000974-2dea4a2b47c4_research.md`

## `sources/bpf-next/crypto/sm4.c`
- Purpose: generic SM4 library implementation providing constants, key expansion, and single-block encrypt/decrypt primitive support for higher-level mode wrappers.
- Important symbols/config: exported tables `crypto_sm4_fk`, `crypto_sm4_ck`, `crypto_sm4_sbox`; internal substitution/linear transforms `sm4_{t_non_lin_sub,key_lin_sub,enc_lin_sub,key_sub,enc_sub,round}`; public `sm4_expandkey()` and `sm4_crypt_block()`.
- Dependencies/integration: uses `<crypto/sm4.h>` for `struct sm4_ctx` and constants, plus endian/unaligned helpers; this file is a reusable primitive library rather than a registered algorithm by itself.
- Risks/study notes: only exact `SM4_KEY_SIZE` keys are accepted; the code exports both round tables and block/key routines, so ABI consumers inside the kernel may rely on these symbols; review endianness carefully, since key/input/output words are loaded and stored in big-endian form.
