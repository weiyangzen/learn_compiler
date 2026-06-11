# Research: sources/bpf-next/drivers/mmc/host/cqhci-crypto.c

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/cqhci-crypto.c`
- Purpose: optional inline-encryption support for CQHCI, translating blk-crypto requests into CQHCI crypto capability/keyslot programming.
- Important symbols/config: `cqhci_crypto_algs[]` currently maps only `BLK_ENCRYPTION_MODE_AES_256_XTS`; key operations are `cqhci_crypto_keyslot_program()` and `cqhci_crypto_keyslot_evict()`. `cqhci_crypto_init()` reads `CQHCI_CCAP`/`CQHCI_CRYPTOCAP`, initializes `mmc->crypto_profile`, clears all keyslots, and forces 128-bit task descriptors.
- Dependencies: blk-crypto/blk-crypto-profile APIs, `struct cqhci_host` crypto fields from `cqhci.h`, MMIO register access, and MMC host crypto profile plumbing.
- Integration role: extends the generic CQHCI path so `cqhci_core` can set `CQHCI_CRYPTO_GENERAL_ENABLE` and append crypto metadata into 128-bit task descriptors.
- Risks: capability matching is strict on algorithm, key size, and supported data unit mask; unsupported combinations silently clear `MMC_CAP2_CRYPTO` at init. Hardware only advertises 32-bit DUN support here (`max_dun_bytes_supported = 4`), so higher-layer assumptions must match.
- Study notes: the init path has two modes: default profile creation vs `uses_custom_crypto_profile`. Keyslot contents are zeroized with `memzero_explicit()` after programming.
