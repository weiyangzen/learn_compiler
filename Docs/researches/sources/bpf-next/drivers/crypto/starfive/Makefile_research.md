# Research: sources/bpf-next/drivers/crypto/starfive/Makefile

Source group: `group-001249-bb7d97f4aecf`
Grouped report: `Docs/researches/groups/group-001249-bb7d97f4aecf_research.md`

## `sources/bpf-next/drivers/crypto/starfive/Makefile`
- Purpose: object composition for the StarFive crypto module.
- Important configuration: when `CONFIG_CRYPTO_DEV_JH7110` is enabled, it builds `jh7110-crypto.o` from `jh7110-cryp.o`, `jh7110-hash.o`, `jh7110-rsa.o`, and `jh7110-aes.o`.
- Dependencies/integration: shows the driver is split into probe/core, hash, RSA, and AES units, all linked into one module.
- Risks: build failure in any listed sub-object breaks the single module; this file also confirms that some referenced functions in visible sources come from unseen `jh7110-hash.c` and `jh7110-rsa.c`.
- Study notes: useful map for repository navigation; `jh7110-cryp.o` is the orchestrator, while `jh7110-aes.o` is just one algorithm family.
