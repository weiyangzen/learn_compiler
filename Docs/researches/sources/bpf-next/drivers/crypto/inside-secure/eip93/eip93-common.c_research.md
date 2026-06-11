# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-common.c

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/eip93-common.c`
Purpose: shared low-level engine support: error decoding, descriptor ring manipulation, scatterlist validation/copying, SA record setup, DMA submission, completion cleanup, and HMAC precompute.  
Important symbols/configuration: `eip93_parse_ctrl_stat_err()`, `eip93_put_descriptor()/get_descriptor()`, `check_valid_request()`, `eip93_set_sa_record()`, `eip93_send_req()`, `eip93_unmap_dma()`, `eip93_handle_result()`, `eip93_hmac_setkey()`.  
Dependencies: Linux DMA/scatterlist APIs, crypto hash APIs for HMAC prehashing, ring/device types from `eip93-main.h`, and register/bitfield macros from `eip93-regs.h`.  
Integration role: all EIP93 skcipher, AEAD, and HMAC setup flow through this file; it is the driver’s descriptor/DMA core.  
Risks/study notes: `check_valid_request()` can allocate temporary SG copies for alignment, but some error exits after partial allocation do not visibly free prior copies; `eip93_send_req()` does not check `idr_alloc()` failure before encoding the ID into `user_id`; SA state DMA mappings are set up as `DMA_TO_DEVICE` but later unmapped as `DMA_FROM_DEVICE`, which is worth reviewing because the engine both consumes and updates state.
