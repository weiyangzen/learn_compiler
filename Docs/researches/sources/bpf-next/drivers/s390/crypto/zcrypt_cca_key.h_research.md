# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_cca_key.h

Source group: `group-003159-267af2e9bdd0`
Grouped report: `Docs/researches/groups/group-003159-267af2e9bdd0_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_cca_key.h`
- Purpose: Inline helpers and token-layout definitions for building CCA key tokens embedded in type-6 RSA requests.
- Important symbols: Packed token structs `t6_keyblock_hdr`, `cca_token_hdr`, `cca_public_sec`, and `cca_pvt_ext_crt_sec`; constants such as `CCA_TKN_HDR_ID_EXT`, `CCA_PVT_USAGE_ALL`, `CCA_PVT_EXT_CRT_SEC_ID_PVT`, and `CCA_PVT_EXT_CRT_SEC_FMT_CL`. `zcrypt_type6_mex_key_en()` assembles a public-key token from `ica_rsa_modexpo` modulus/exponent buffers. `zcrypt_type6_crt_key()` builds a private CRT token from CRT components and synthesizes a public section with exponent `0x010001`.
- Dependencies/configuration: Consumes userspace `ica_rsa_modexpo*` structs and uses `copy_from_user()`. Assumes type-6 message formatting expectations from the surrounding zcrypt message code.
- Integration role: This is low-level ABI marshalling used when constructing CCA RSA requests for hardware.
- Risks: These helpers perform direct user copies and size arithmetic on attacker-controlled lengths; they include `WARN_ON_ONCE(... > 512)` plausibility guards, but callers still need to have validated lengths before invoking them. Structure packing and exact section lengths are protocol-critical.
- Study notes: The CRT helper deliberately does not embed the real modulus in the public section for private keys; it inserts only a fixed public exponent and marks the modulus bytes as absent per the token convention described in comments.
