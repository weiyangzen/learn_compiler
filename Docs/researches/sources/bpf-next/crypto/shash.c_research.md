# Research: sources/bpf-next/crypto/shash.c

Source group: `group-000974-2dea4a2b47c4`
Grouped report: `Docs/researches/groups/group-000974-2dea4a2b47c4_research.md`

## `sources/bpf-next/crypto/shash.c`
- Purpose: core frontend for synchronous hash (`shash`) transforms; handles keying, init/update/final/digest flow, state import/export, cloning, allocation, registration, and instance registration for the kernel crypto API.
- Important symbols/config: `crypto_shash_setkey()`, `crypto_shash_init()`, `crypto_shash_finup()`, `crypto_shash_digest()`, `{export,import}{,_core}()`, `crypto_clone_shash()`, `hash_prepare_alg()`, `shash_prepare_alg()`, and `crypto_shash_type`; flag-sensitive paths use `CRYPTO_TFM_NEED_KEY`, `CRYPTO_AHASH_ALG_BLOCK_ONLY`, `CRYPTO_AHASH_ALG_FINAL_NONZERO`, and `CRYPTO_AHASH_ALG_FINUP_MAX`.
- Dependencies/integration: depends on internal hash definitions from `"hash.h"` plus crypto core registration/spawn helpers, proc/netlink reporting, and scatterwalk-style state layout conventions; block-only algorithms get extra `descsize`/`statesize` storage (`blocksize + 1`) for tail buffering and saved partial length.
- Risks/study notes: block-only `finup` buffering/import/export is the trickiest logic here, especially the tail-length byte and overflow check in `crypto_shash_import()`; defaults intentionally return `-ENOSYS` for unsupported `setkey`/`export_core`/`import_core`; `hash_prepare_alg()` rejects nonzero `cra_alignmask`, so hash implementations cannot rely on generic alignmask handling here.
