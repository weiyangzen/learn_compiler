# Research: sources/bpf-next/drivers/crypto/tegra/tegra-se.h

Source group: `group-001251-197cd6edef8b`
Grouped report: `Docs/researches/groups/group-001251-197cd6edef8b_research.md`

## `sources/bpf-next/drivers/crypto/tegra/tegra-se.h`
- Purpose: shared Tegra SE register definitions, command-field macros, enums, core structs, and small helpers.
- Important symbols:
  - Register/bitfield macros for SHA and AES engines: `SE_SHA_*`, `SE_AES_*`, `SE_CFG_*`, `SE_CRYPTO_CFG_*`, `SE_LAST_BLOCK_*`.
  - Core runtime structs: `tegra_se`, `tegra_se_hw`, `tegra_se_regs`, `tegra_se_cmdbuf`, `tegra_se_datbuf`, `tegra_se_alg`.
  - Algorithm mapping helper: `se_algname_to_algid()`.
  - Host1x command encoders: `host1x_opcode_*()` and `se_host1x_opcode_*()` wrappers.
  - Reserved keyslot helpers: `tegra_key_submit_reserved_aes()`, `tegra_key_submit_reserved_xts()`, `tegra_key_is_reserved()`.
- Dependencies: host1x, IOMMU, crypto types, and Linux bitfield helpers.
- Integration role: acts as the ABI between Tegra algorithm files and the transport/key-management layers. Most host1x command streams are assembled from these macros directly.
- Risks/study notes:
  - `se_algname_to_algid()` maps `"ccm(aes)"` to `SE_ALG_CBC_MAC`; the actual CCM implementation is layered in C, not a dedicated enum.
  - `SE_CRYPTO_CFG_XTS_DECRYPT` is defined twice identically.
  - The `manifest` callback signature includes `user`, but current call sites always use `se->owner` set at probe.
