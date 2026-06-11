# Research: sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_algs.c

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptvf_algs.c`
- Purpose: Linux crypto API front-end for CPT VF symmetric ciphers, building firmware contexts and scatter-gather request descriptors.
- Important symbols/config: `cvm_callback`, `create_ctx_hdr`, `create_input_list`, `create_output_list`, `cvm_enc_dec`, key setup helpers for AES/DES3/XTS, and the `skcipher_alg` table.
- Dependencies/integration/risk: depends on `cptvf_do_request()` from the request manager and context structs from `cptvf_algs.h`. Risks: `sg_virt()` assumes CPU-mappable scatterlist segments, `dev_handle.cdev[smp_processor_id()]` couples request routing to CPU index, and algorithm registration waits until `dev_count == 3`, which means registration happens only when the fourth device is added.
