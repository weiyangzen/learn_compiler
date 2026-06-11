# Research: sources/bpf-next/drivers/crypto/tegra/tegra-se-aes.c

Source group: `group-001251-197cd6edef8b`
Grouped report: `Docs/researches/groups/group-001251-197cd6edef8b_research.md`

## `sources/bpf-next/drivers/crypto/tegra/tegra-se-aes.c`
- Purpose: NVIDIA Tegra SE AES-side algorithm implementation. It registers skcipher (`cbc/ecb/ctr/xts`), AEAD (`gcm/ccm`), and ahash-style `cmac(aes)` handlers on top of `crypto_engine` and host1x command submission.
- Important symbols:
  - Contexts: `tegra_aes_ctx`, `tegra_aead_ctx`, `tegra_cmac_ctx` and matching request contexts.
  - HW config builders: `tegra234_aes_crypto_cfg()`, `tegra234_aes_cfg()`, `tegra_aes_prep_cmd()`, `tegra_gmac_prep_cmd()`, `tegra_gcm_*_prep_cmd()`, `tegra_cbcmac_prep_cmd()`, `tegra_ctr_prep_cmd()`.
  - Request executors: `tegra_aes_do_one_req()`, `tegra_gcm_do_one_req()`, `tegra_ccm_do_one_req()`, `tegra_cmac_do_one_req()`.
  - Registration tables: `tegra_aes_algs[]`, `tegra_aead_algs[]`, `tegra_cmac_algs[]`.
- Dependencies: Linux crypto engine, scatterwalk, DMA coherent buffers, host1x submission via `tegra_se_host1x_submit()`, and keyslot helpers from `tegra-se-key.c`.
- Integration role: converts crypto API requests into staged SE command streams. GCM/CCM are explicitly decomposed into multiple hardware operations rather than single monolithic descriptors.
- Risks visible here:
  - `tegra_aes_do_one_req()` updates IV and copies output even if `tegra_se_host1x_submit()` fails; no `ret` check guards postprocessing.
  - `tegra_ccm_do_one_req()` has an apparent uninitialized `ret` path when `inbuf` allocation fails and jumps to `out_finalize`.
  - `tegra_ccm_do_one_req()` frees `outbuf` using `inbuf.size` and `inbuf` using `outbuf.size`; sizes happen to match in current allocation logic, but cleanup is semantically swapped.
  - `tegra_cmac_export()` / `tegra_cmac_import()` memcpy the whole request context, including live buffer pointers/DMA addresses, which is fragile as serialized state.
- Study notes:
  - `se_algname_to_algid()` in the header explains how algorithm names map to the `SE_ALG_*` enum used here.
  - CCM is implemented as CBC-MAC + CTR, not via a dedicated CCM hardware mode.
  - GCM is split into optional GMAC over AAD, encrypt/decrypt over payload, then FINAL/tag generation or verification.
