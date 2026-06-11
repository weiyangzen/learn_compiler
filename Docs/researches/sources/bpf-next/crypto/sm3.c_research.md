# Research: sources/bpf-next/crypto/sm3.c

Source group: `group-000974-2dea4a2b47c4`
Grouped report: `Docs/researches/groups/group-000974-2dea4a2b47c4_research.md`

## `sources/bpf-next/crypto/sm3.c`
- Purpose: registers a synchronous hash implementation for SM3 by wrapping lower-level library routines from `<crypto/sm3.h>`.
- Important symbols/config: `SM3_CTX()` desc-context accessor, ops `{crypto_sm3_init,update,final,digest,export_core,import_core}`, and `sm3_alg` with names `"sm3"` / `"sm3-lib"`, priority `300`, block size `SM3_BLOCK_SIZE`, and `descsize = sizeof(struct sm3_ctx)`.
- Dependencies/integration: depends on the generic shash frontend from `crypto/internal/hash.h`; module init/exit call `crypto_register_shash()` / `crypto_unregister_shash()`, and aliases expose both canonical and library-style names.
- Risks/study notes: export/import are raw `memcpy()` of `struct sm3_ctx`, so state layout must remain valid for in-kernel users; `digest()` bypasses incremental state and directly calls `sm3()`, making it a good reference path when comparing one-shot vs streaming behavior.
