# Research: sources/bpf-next/drivers/crypto/nx/nx-aes-cbc.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx-aes-cbc.c`
Purpose: NX-backed AES-CBC skcipher implementation. Important symbols: `cbc_aes_nx_set_key()` selects AES-128/192/256 properties and programs CPB mode/key; `cbc_aes_nx_crypt()` loops over request segments via `nx_build_sg_lists()` and `nx_hcall_sync()`, updating IV from hardware chaining value `cv`; exported algorithm is `nx_cbc_aes_alg`. Dependencies/integration: uses shared `struct nx_crypto_ctx`, `nx_csbcpb` layout, per-alg property table from `nx.h`, and registration from `nx.c`. Risks/study notes: processing is serialized by `nx_ctx->lock`; zero in/out lengths are rejected; IV mutation happens in place after each chunk, so callers rely on standard skcipher IV update semantics.
