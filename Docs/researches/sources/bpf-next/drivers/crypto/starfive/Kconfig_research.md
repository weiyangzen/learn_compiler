# Research: sources/bpf-next/drivers/crypto/starfive/Kconfig

Source group: `group-001249-bb7d97f4aecf`
Grouped report: `Docs/researches/groups/group-001249-bb7d97f4aecf_research.md`

## `sources/bpf-next/drivers/crypto/starfive/Kconfig`
- Purpose: build-time enablement for the StarFive JH7110 crypto driver.
- Important configuration: `CRYPTO_DEV_JH7110` is tristate, depends on `SOC_STARFIVE && AMBA_PL08X` or `COMPILE_TEST`, and also on `HAS_DMA`.
- Selected dependencies: enables `CRYPTO_ENGINE` and a broad software stack of AES/CCM/GCM/ECB/CBC/CTR, HMAC, SHA256/SHA512/SM3, and RSA primitives, indicating the driver uses both offload and software fallback helpers.
- Integration role: this is the entry point that makes the StarFive driver family buildable as `jh7110-crypto`.
- Risks: the `select` list is broad; it pulls in fallback-capable primitives and may increase kernel feature surface even if only some algorithms are used at runtime.
- Study notes: useful for understanding why the StarFive sources freely allocate fallback tfms like `ecb(aes-lib)` and `gcm_base(...)`.
