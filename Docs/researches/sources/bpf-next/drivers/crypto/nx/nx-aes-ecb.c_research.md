# Research: sources/bpf-next/drivers/crypto/nx/nx-aes-ecb.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx-aes-ecb.c`
Purpose: NX-backed AES-ECB skcipher implementation. Important symbols: `ecb_aes_nx_set_key()`, `ecb_aes_nx_crypt()`, and exported `nx_ecb_aes_alg`; key sizes 128/192/256 map into `nx_ctx->props` slots and CPB key-size fields. Dependencies/integration: simplest AES mode, reusing generic scatterlist builder and hypervisor call path from `nx.c`. Risks/study notes: no IV handling; request chunking still depends on `nx_build_sg_lists()` and platform SG limits, so large requests may be split across multiple hardware calls.
