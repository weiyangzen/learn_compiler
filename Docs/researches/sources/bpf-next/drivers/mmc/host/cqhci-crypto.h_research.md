# Research: sources/bpf-next/drivers/mmc/host/cqhci-crypto.h

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/cqhci-crypto.h`
- Purpose: small crypto glue header for CQHCI, with `CONFIG_MMC_CRYPTO` feature gating.
- Important symbols/config: `cqhci_crypto_init()` declaration/stub; inline `cqhci_crypto_prep_task_desc()` that emits descriptor bits 64-127 using `CQHCI_CRYPTO_ENABLE_BIT`, `CQHCI_CRYPTO_KEYSLOT()`, and `bc_dun[0]`.
- Dependencies: `struct mmc_request`, MMC crypto context fields (`mrq->crypto_ctx`, `mrq->crypto_key_slot`), and `cqhci.h` bit definitions.
- Integration role: lets `cqhci-core.c` compile the same descriptor-preparation code regardless of whether MMC crypto is enabled.
- Risks: assumes all DUNs fit in 32 bits and only checks with `WARN_ON_ONCE`; functional correctness depends on `cqhci_crypto_init()` having forced 128-bit task descriptors when crypto is active.
- Study notes: no runtime logic beyond descriptor bit packing; the non-crypto build reduces to no-op helpers.
