# Research: sources/bpf-next/drivers/crypto/nx/Kconfig

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/Kconfig`
Purpose: build-time feature switches for IBM Power NX encryption and 842 compression drivers. Important configuration: `CRYPTO_DEV_NX_ENCRYPT`, `CRYPTO_DEV_NX_COMPRESS`, plus platform splits `CRYPTO_DEV_NX_COMPRESS_PSERIES` and `CRYPTO_DEV_NX_COMPRESS_POWERNV`; encryption depends on `PPC_PSERIES && IBMVIO && !CPU_LITTLE_ENDIAN`, compression backends depend on `PPC_VAS` plus platform. Dependencies/integration: selects core crypto symbols like `CRYPTO_AES`, `CRYPTO_CCM`, `CRYPTO_ALGAPI`, and `842_DECOMPRESS`, controlling the objects wired up in the local `Makefile`. Risks/study notes: enablement is platform- and endianness-sensitive, and compression support is split so `CRYPTO_DEV_NX_COMPRESS` alone is insufficient without one backend.
