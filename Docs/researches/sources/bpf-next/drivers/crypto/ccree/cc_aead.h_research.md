# Research: sources/bpf-next/drivers/crypto/ccree/cc_aead.h

Source group: `group-001231-3c89a0b29c5f`
Grouped report: `Docs/researches/groups/group-001231-3c89a0b29c5f_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_aead.h`
- Purpose: defines AEAD request-local state and constants shared between AEAD core logic and the buffer manager.
- Important symbols: `struct aead_req_ctx` carries MAC scratch buffers, synthesized IVs, GCM/CCM helper buffers, DMA addresses, SG/MLLI metadata, mode flags, and operation mode (`plaintext_authenticate_only` for RFC4543).
- Configuration constants: CCM offsets (`CCM_B0_OFFSET`, `CCM_A0_OFFSET`, `CCM_CTR_COUNT_0_OFFSET`), RFC4106/RFC4543 IV layout constants, `MAX_MAC_SIZE`, and `CCM_CONFIG_BUF_SIZE` are hardware-facing layout definitions.
- Dependencies: pulls in Linux crypto headers plus `async_gen_req_ctx`, `cc_mlli`, and DMA buffer typing from other driver headers.
- Integration role: this is the shared contract between `cc_aead.c` descriptor setup and `cc_buffer_mgr.c` mapping/unmapping.
- Risks/study notes: this struct is large and stateful, so the explicit `memset()` in encrypt/decrypt entry points is important; several fields are cacheline-aligned to avoid HW/CPU coherence issues; `ccm_header_size_null = -1` is a sentinel used to distinguish “not CCM” from “zero-length AAD”.
