# Research: sources/bpf-next/arch/riscv/crypto/Kconfig

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/crypto/Kconfig`
Purpose: Kconfig for RISC-V vector-crypto accelerated AES and SM4 algorithms.

Important symbols/configuration: `CRYPTO_AES_RISCV64` depends on 64-bit, vector-crypto-capable toolchain, and efficient vector unaligned access; `CRYPTO_SM4_RISCV64` has similar gating. AES selects `CRYPTO_LIB_AES`/`CRYPTO_SKCIPHER`; SM4 selects `CRYPTO_ALGAPI`/`CRYPTO_SM4`.

Dependencies/integration: pairs with `crypto/Makefile` and runtime ISA checks in glue code; build-time dependencies intentionally narrower than runtime extension checks.

Risks: assumes vector crypto and efficient vector unaligned accesses are worthwhile/available; unsupported toolchains prevent build.

Study notes: build-time enablement does not imply runtime registration; runtime still probes extensions.
