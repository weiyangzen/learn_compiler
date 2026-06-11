# Research: sources/bpf-next/drivers/crypto/ti/Kconfig

Source group: `group-001251-197cd6edef8b`
Grouped report: `Docs/researches/groups/group-001251-197cd6edef8b_research.md`

## `sources/bpf-next/drivers/crypto/ti/Kconfig`
- Purpose: Kconfig entry for TI DTHE V2 crypto engine support.
- Important configuration:
  - Symbol: `CRYPTO_DEV_TI_DTHEV2`.
  - Depends on `ARCH_K3 || COMPILE_TEST`.
  - Selects `CRYPTO_ENGINE`, skcipher modes (`ECB/CBC/CTR/XTS`), AEAD modes (`GCM/CCM`), and `SG_SPLIT`.
- Integration role: declares the TI driver as an async crypto-engine-backed hardware offload path on TI K3 SoCs.
- Study note: selected algorithms line up with the TI Makefile, which currently only builds common and AES objects in this subset.
