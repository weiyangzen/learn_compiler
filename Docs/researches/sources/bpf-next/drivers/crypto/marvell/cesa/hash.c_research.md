# Research: sources/bpf-next/drivers/crypto/marvell/cesa/hash.c

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/cesa/hash.c`
- Purpose: async hash/HMAC implementation for Marvell CESA, covering MD5, SHA1, SHA256 plus HMAC variants on top of the Linux `ahash` API.
- Important symbols: `mv_cesa_ahash_req_ops` wires request lifecycle; `mv_cesa_ahash_{update,final,finup}` drive streaming; `mv_cesa_ahash_{export,import}` serialize state; `mv_{md5,sha1,sha256}_alg` and `mv_ahmac_*_alg` register algorithms.
- Dependencies: Linux crypto core (`ahash`, HMAC helpers, digest constants), DMA/SG APIs, and many CESA helpers from `cesa.h` such as op-template mutation, TDMA chaining, engine selection, and SRAM transfers.
- Integration role: bridges Linux hash requests into either direct SRAM-fed execution or TDMA chains, handles fragment mode transitions, hardware state register programming, endian conversion, cache/padding buffers, and final result extraction.
- Risks: logic is very stateful around `cache_ptr`, `last_req`, and fragment mode; padding is partly hardware-assisted and partly software-generated depending on length limits; cleanup path order matters because DMA buffers, SG mappings, and cached tail bytes are all reused across updates.
- Study notes: the core split is “standard/SRAM path” vs “DMA/TDMA path”; HMAC setup is partly software precomputation of ipad/opad states, then normal hash flow continues with preloaded IVs.
