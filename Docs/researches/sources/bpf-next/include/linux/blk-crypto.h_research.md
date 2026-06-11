# Research: sources/bpf-next/include/linux/blk-crypto.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/blk-crypto.h`
Purpose: common block-layer inline-encryption types and submission helpers, including fallback to software crypto when hardware cannot service a bio.

Important symbols/configuration: enums for encryption modes (`BLK_ENCRYPTION_MODE_*`) and key types (`RAW`, `HW_WRAPPED`); size limits (`BLK_CRYPTO_MAX_*`, `BLK_CRYPTO_SW_SECRET_SIZE`); immutable key/config structs (`blk_crypto_config`, `blk_crypto_key`); per-bio context `bio_crypt_ctx`; `CONFIG_BLK_INLINE_ENCRYPTION`-guarded helpers for setting/cloning crypt contexts and preparing/using keys; generic submission path `blk_crypto_submit_bio()` which calls `__blk_crypto_submit_bio()` and falls back to plain `submit_bio()` if already supported or no crypto context.

Dependencies: `linux/minmax.h`, `linux/types.h`, `uapi/linux/blk-crypto.h`, then `blk_types.h` and `blkdev.h`.

Integration role: ABI between filesystems/bio submitters that want encryption and lower block/driver code that may do native inline crypto or crypto-API fallback.

Risks: config-disabled path only provides `bio_has_crypt_ctx()`/`bio_crypt_ctx()` stubs; code must not assume encryption support exists. The comments emphasize immutability and lifetime rules for `blk_crypto_key`; premature free/eviction would be a serious bug. `blk_crypto_submit_bio()` hides potentially complex fallback behavior, including bio cloning and delayed completion.

Study notes: follow the layering: key/config definition here, profile/capabilities in `blk-crypto-profile.h`, queue registration in `blkdev.h`.
