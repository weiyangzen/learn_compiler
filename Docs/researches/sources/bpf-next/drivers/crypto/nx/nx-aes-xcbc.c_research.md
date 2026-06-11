# Research: sources/bpf-next/drivers/crypto/nx/nx-aes-xcbc.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx-aes-xcbc.c`
Purpose: NX-backed AES-XCBC-MAC shash implementation. Important symbols: descriptor-local `struct xcbc_state`, `nx_xcbc_set_key()`, special zero-length handler `nx_xcbc_empty()`, init/update/finup functions, and exported `nx_shash_aes_xcbc_alg`. Dependencies/integration: uses AES ECB temporarily to synthesize RFC 3566-derived subkeys for the empty-message case, then restores XCBC CPB mode; initialization chains through `nx_crypto_ctx_aes_xcbc_init2()`. Risks/study notes: update returns leftover bytes rather than fully buffering partial blocks locally, matching block-only hash expectations; mode switching inside one CPB is subtle and relies on restoring original mode/key state after the empty-path fast path.
