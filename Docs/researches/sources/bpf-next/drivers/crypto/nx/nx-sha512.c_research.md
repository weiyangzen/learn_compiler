# Research: sources/bpf-next/drivers/crypto/nx/nx-sha512.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx-sha512.c`
Purpose: NX-backed SHA-512 shash implementation, mirroring the SHA-256 structure with 128-bit bit-length accounting. Important symbols: `struct sha512_state_be`, `nx_crypto_ctx_sha512_init()`, `nx_sha512_{init,update,finup,export,import}()`, and exported `nx_shash_sha512_alg`. Dependencies/integration: same shared NX transport and property mechanisms as SHA-256, but using SHA-512 CPB layouts and a two-word message length. Risks/study notes: `count[0]/count[1]` overflow handling is explicit in update; final bit-length fields are derived manually and should be preserved if refactoring.
