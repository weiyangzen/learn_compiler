# Research: sources/bpf-next/crypto/lskcipher.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/lskcipher.c`
Purpose: core support for the `lskcipher` frontend, a linear synchronous cipher abstraction and compatibility wrapper for scatterlist-based use. Important symbols: `crypto_lskcipher_{setkey,encrypt,decrypt}`, unaligned slow paths, `crypto_lskcipher_crypt_sg()` for `skcipher_request` bridging, and helper registration/allocation functions like `crypto_register_lskcipher()` and `lskcipher_alloc_instance_simple()`. Dependencies: `skcipher.h`, crypto instance/spawn machinery, procfs/netlink reporting hooks, and alignment helpers. Integration role: infrastructure layer used by lskcipher algorithms and simple mode templates. Risks/study notes: the unaligned fallback copies through page-sized buffers and updates IV/state manually, so performance and partial-state correctness depend on algorithm `chunksize`/`statesize` metadata being accurate.
