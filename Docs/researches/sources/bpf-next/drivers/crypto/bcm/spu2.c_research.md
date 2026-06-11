# Research: sources/bpf-next/drivers/crypto/bcm/spu2.c

Source group: `group-001224-9d881be293c8`
Grouped report: `Docs/researches/groups/group-001224-9d881be293c8_research.md`

## `sources/bpf-next/drivers/crypto/bcm/spu2.c`
- Purpose: SPU2-specific implementation of the same generic SPU API, centered on FMD/OMD header generation rather than SPU-M’s MH/SCTX/BDESC format. Includes translation from generic enums to SPU2 wire values and verbose header dump helpers.
- Important symbols/dependencies: `spu2_cipher_xlate()` / `spu2_hash_xlate()` map generic types into `spu2.h` enums; `spu2_fmd_ctrl{0,1,2,3}_write()` populate 64-bit control words; `spu2_create_request()` handles AEAD/skcipher request assembly, including special GCM/RFC4543 cases where payload-less GCM is converted into a hash-only path.
- Risks/study notes: mutates caller-owned parameter structs (`req_opts->auth_first`, `hash_parms->key_len`, `cipher_parms->key_len`, `cipher_parms->iv_len` in CCM update), so higher layers must not assume immutability; `spu2_cipher_req_finish()` ORs `data_size` into `ctrl3` without clearing prior payload bits, which looks fragile if a cached header is reused across varying request sizes.
