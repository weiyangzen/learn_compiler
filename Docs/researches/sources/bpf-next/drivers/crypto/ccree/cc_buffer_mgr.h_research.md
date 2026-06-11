# Research: sources/bpf-next/drivers/crypto/ccree/cc_buffer_mgr.h

Source group: `group-001231-3c89a0b29c5f`
Grouped report: `Docs/researches/groups/group-001231-3c89a0b29c5f_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_buffer_mgr.h`
- Purpose: exposes buffer/DMA abstractions and request-mapping APIs used by cipher, hash, and AEAD code.
- Important symbols: `enum cc_req_dma_buf_type` distinguishes no buffer/DLLI/MLLI; `struct cc_mlli` stores SRAM address plus SG/MLLI counts; `struct mlli_params` owns DMA-pool allocated MLLI memory.
- Integration role: forms the interface between algorithm code and SG/DMA plumbing, especially `cc_map_aead_request()` and `cc_map_cipher_request()`.
- Dependencies: depends on `cc_driver.h` for driver context and common types.
- Risks/study notes: callers must maintain strict map/unmap symmetry and populate the matching request-context layout expected by these APIs.
