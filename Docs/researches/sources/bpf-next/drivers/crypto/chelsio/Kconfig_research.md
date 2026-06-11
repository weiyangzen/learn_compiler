# Research: sources/bpf-next/drivers/crypto/chelsio/Kconfig

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/chelsio/Kconfig`
- Purpose: build-time configuration entry for the Chelsio crypto coprocessor driver.
- Important symbols/configuration: `CONFIG_CRYPTO_DEV_CHELSIO` is a tristate gated on `CHELSIO_T4`; it selects AES, GF128MUL, SHA1, SHA256, SHA512 library helpers plus `CRYPTO_AUTHENC`.
- Integration role: this exposes the driver in kernel config and ensures the required crypto helper libraries are linked when enabled.
- Risks: dependency is coarse-grained on the CXGB4 adapter family; there is no finer feature gating in this file.
- Study notes: help text states the built module name is `chcr`, which matches the Makefile.
