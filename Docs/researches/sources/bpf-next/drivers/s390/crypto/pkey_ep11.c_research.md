# Research: sources/bpf-next/drivers/s390/crypto/pkey_ep11.c

Source group: `group-003159-267af2e9bdd0`
Grouped report: `Docs/researches/groups/group-003159-267af2e9bdd0_research.md`

## `sources/bpf-next/drivers/s390/crypto/pkey_ep11.c`
- Purpose: EP11-backed `pkey_handler` implementation for s390 protected-key operations. It recognizes EP11 key blobs, locates usable APQNs, generates EP11 AES keys, converts EP11 blobs to protected keys, and verifies EP11 tokens.
- Important symbols: `is_ep11_key()` and `is_ep11_keytype()` gate handler eligibility; `ep11_apqns4key()` and `ep11_apqns4type()` resolve matching APQNs via `ep11_findcard2()`; `ep11_key2protkey()` validates blob formats then calls `ep11_kblob2protkey()`; `ep11_gen_key()` and `ep11_clr2key()` only support AES secure-key generation; `ep11_verifykey()` identifies token subtype and current MKVP match; `ep11_slowpath_key2protkey()` converts a clear key token by synthesizing an EP11 secure key first.
- Dependencies/configuration: Relies on `zcrypt_ep11misc.h`, `zcrypt_ccamisc.h`, and `pkey_base.h` for token layouts, blob validators, APQN discovery, and handler registration. Uses `zcrypt_wait_api_operational()` before card interaction. `PKEY_XFLAG_NOMEMALLOC` is translated to `ZCRYPT_XFLAG_NOMEMALLOC`. Module device table is only emitted when built as `CONFIG_PKEY_EP11=m`.
- Integration role: Registers `ep11_handler` at module init so the generic pkey layer can dispatch EP11 key parsing, generation, verification, and protected-key derivation to this module. It also supports wildcard APQN input (`0xFFFF/0xFFFF`) by self-selecting cards.
- Risks: Several paths insist on `PKEY_FLAGS_MATCH_CUR_MKVP`; callers asking for alternate MKVP matching get `-EINVAL`. ECC support is only partial here: ECC blobs are accepted for verification/protected-key conversion, but generation/clear-to-key only handle AES. `ep11_key2protkey()` repeatedly re-checks blob type/version inside the APQN loop, so malformed inputs are rejected late but consistently.
- Study notes: The distinction between `TOKVER_EP11_AES` and `TOKVER_*_WITH_HEADER` matters throughout. Extractable blobs force minimum hardware/API requirements (`ZCRYPT_CEX7`, `EP11_API_V4/V6`). The “slowpath” is specifically for clear key tokens, not generic EP11 blobs.
