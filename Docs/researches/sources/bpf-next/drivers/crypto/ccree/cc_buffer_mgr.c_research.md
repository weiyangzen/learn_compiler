# Research: sources/bpf-next/drivers/crypto/ccree/cc_buffer_mgr.c

Source group: `group-001231-3c89a0b29c5f`
Grouped report: `Docs/researches/groups/group-001231-3c89a0b29c5f_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_buffer_mgr.c`
- Purpose: central DMA/scatterlist/MLLI handling for cipher, AEAD, and hash requests.
- Important symbols: `struct buffer_array` is a transient plan for building MLLI tables; `cc_map_cipher_request()`, `cc_map_aead_request()`, `cc_map_hash_request_update()/final()` map SGs and auxiliary buffers; `cc_unmap_*()` free the mappings and DMA pool allocations.
- Descriptor-prep support: `cc_generate_mlli()` builds HW link tables from SGs, `cc_aead_chain_assoc()/iv()/data()` split AEAD input into assoc/data/IV views, and `cc_prepare_aead_data_*()` computes where the ICV lives for contiguous vs fragmented tails.
- Dependencies: Linux DMA/scatterwalk helpers, `cc_lli_defs` for LLI formatting, and request-context definitions from cipher/hash/AEAD headers.
- Integration role: all execution paths in `cc_cipher.c` and `cc_aead.c` depend on this file to convert Linux SG requests into DLLI/MLLI buffers the descriptor engine can consume.
- Risks/study notes: in-place vs out-of-place and single-pass vs double-pass AEAD paths are subtle and easy to regress; fragmented-tag handling copies MAC bytes into temporary buffers on some paths; `cc_copy_sg_portion()` uses inclusive-looking length math (`end - to_skip + 1`), so callers passing `start, start + len` deserve careful review.
