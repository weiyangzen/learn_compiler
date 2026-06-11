# Research: sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-hash.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-hash.c`
- Purpose: Implements MD5 and SHA1 hashing over the Sun4i SS engine, including incremental update/final, import/export of partial state, and hardware padding/finalization.
- Important symbols/config: `sun4i_hash_*` family; `sun4i_req_ctx` carries buffered partial block, byte count, saved hash state, and flags `SS_HASH_UPDATE`/`SS_HASH_FINAL`; `SS_TIMEOUT` bounds polling for `SS_DATA_END`.
- Dependencies: ahash CryptoAPI, SG iterators/copy helpers, endianness helpers, runtime PM ownership established at tfm init, variant flag `sha1_in_be`.
- Integration role: used by the ahash templates from `sun4i-ss-core.c`, exposing init/update/final/finup/digest and import/export hooks to the kernel crypto layer.
- Risks/study notes: finalization is manual and sensitive to block/padding math; comments note uncertainty about when digest registers become valid and add `ndelay(1)` after completion; `sun4i_hash_export_md5()` initializes default hash words with `SHA1_H*` constants in visible code, which is suspicious for MD5 state export and worth targeted review.
