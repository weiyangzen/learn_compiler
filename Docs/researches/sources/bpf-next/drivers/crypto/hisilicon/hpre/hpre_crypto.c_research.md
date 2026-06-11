# Research: sources/bpf-next/drivers/crypto/hisilicon/hpre/hpre_crypto.c

Source group: `group-001234-f2f631e2896f`
Grouped report: `Docs/researches/groups/group-001234-f2f631e2896f_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/hpre/hpre_crypto.c`
- Purpose: crypto API implementation for HPRE asymmetric acceleration: RSA akcipher, DH kpp, and ECDH kpp over selected NIST curves.
- Important symbols/config:
  - Context/request state lives in `struct hpre_ctx` and `struct hpre_asym_request`; per-algorithm key material is in `hpre_rsa_ctx`, `hpre_dh_ctx`, `hpre_ecdh_ctx`.
  - Request completion uses SQE tag back-pointers plus callbacks (`hpre_rsa_cb`, `hpre_dh_cb`, `hpre_ecdh_cb`).
  - Hardware result validation is centralized in `hpre_alg_res_post_hf()`.
  - Registered algorithms: `rsa`, `dh`, and `ecdh_curves[]` for `ecdh-nist-p192/p256/p384`.
  - Fallback policy is explicit: unsupported key sizes or missing QPs route to software tfms (`rsa-generic`, generic `dh`, generic `ecdh-*`).
- Dependencies:
  - Linux crypto asymmetric APIs (`akcipher`, `kpp`), RSA/DH/ECDH key decoders/parsers, scatterwalk, DMA APIs, QM send path via `hisi_qp_send()`.
  - ECC support depends on `ecc_get_curve()` and driver V3/ECC queue type support.
- Integration role:
  - `hpre_ctx_init()` allocates a QM queue pair from the shared HPRE device pool; `hpre_algs_register()` / `hpre_algs_unregister()` manage global algorithm registration across device instances.
  - `hpre_main.c` supplies device/QM lifetime; this file supplies per-request formatting and completion logic.
- Risks:
  - Several fast paths assume `sg_virt()` availability for request buffers; non-linear/highmem-backed scatterlists would be fragile if callers violate expectations.
  - DMA lifetime handling is split across multiple helpers and differs between RSA/DH/ECDH, which makes cleanup bugs easy to introduce.
  - Global registration count `hpre_available_devs` means algorithm registration is process-wide, while actual work still depends on per-tfm queue allocation and fallback behavior.
  - ECC support is narrower than the device capability enum suggests: only P192/P256/P384 are exposed here.
- Study notes:
  - RSA key storage layout is hardware-specific: public key buffer stores `e || n`, private key buffer stores `d || n`, CRT buffer stores `dq || dp || q || p || qinv`.
  - DH special-cases `g == 2` with `ctx->crt_g2_mode`, mapping to `HPRE_ALG_DH_G2`.
  - ECDH pads hardware operands to 256- or 384-bit lanes and post-processes output back to compact `x || y`.
