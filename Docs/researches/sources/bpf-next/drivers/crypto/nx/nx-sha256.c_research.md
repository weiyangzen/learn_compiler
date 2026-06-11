# Research: sources/bpf-next/drivers/crypto/nx/nx-sha256.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx-sha256.c`
Purpose: NX-backed SHA-256 shash implementation with export/import support. Important symbols: big-endian internal `struct sha256_state_be`, `nx_crypto_ctx_sha256_init()`, `nx_sha256_{init,update,finup,export,import}()`, and exported `nx_shash_sha256_alg`. Dependencies/integration: uses CPB SHA-256 fields from `nx_csbcpb.h`, shared SG/hcall machinery, and `nx_driver.of.max_sg_len`/per-alg property limits. Risks/study notes: update only processes full blocks and returns leftover byte count; final call sets `message_bit_length` from accumulated byte count; import/export serialize native logical state rather than raw CPB memory.
