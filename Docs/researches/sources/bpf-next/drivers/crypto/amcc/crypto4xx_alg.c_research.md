# Research: sources/bpf-next/drivers/crypto/amcc/crypto4xx_alg.c

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/amcc/crypto4xx_alg.c`
Purpose: algorithm-specific setup for PPC4xx skcipher and AEAD modes, translating Linux CryptoAPI requests into dynamic Security Associations (SAs) and `crypto4xx_build_pd()` calls. Important symbols: `set_dynamic_sa_command_{0,1}()` build hardware SA command words; `crypto4xx_setkey_aes*()` allocate/fill inbound and outbound SAs; CTR has both RFC3686 and generic variants, with `crypto4xx_ctr_crypt()` falling back when only the final 32-bit counter would overflow; AEAD support covers CCM and GCM with `crypto4xx_aead_need_fallback()` rejecting unsupported assoclen/authsize/IV forms. Dependencies/integration: depends heavily on `crypto4xx_sa.h` layout helpers and `crypto4xx_build_pd()` from core; software fallbacks are provisioned for CTR, CCM, and GCM edge cases. Risks/study notes: fallback policy is correctness-driven, especially for CTR counter overflow and CCM IV-field limits; GCM computes the hash subkey in software (`crypto4xx_compute_gcm_hash_key_sw()`), so correctness spans both software and hardware setup.
