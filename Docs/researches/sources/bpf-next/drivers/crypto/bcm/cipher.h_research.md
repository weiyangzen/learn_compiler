# Research: sources/bpf-next/drivers/crypto/bcm/cipher.h

Source group: `group-001223-b194606069ed`
Grouped report: `Docs/researches/groups/group-001223-b194606069ed_research.md`

## `sources/bpf-next/drivers/crypto/bcm/cipher.h`
- Purpose: shared definitions for the Broadcom SPU crypto driver, covering algorithm descriptors, per-session/per-request context, fixed message buffers, hardware vtable, counters, and device-global state.
- Important symbols: `struct iproc_alg_s` couples kernel algorithm structs with SPU cipher/auth metadata; `struct spu_msg_buf` is the packed request/response scratch space; `struct iproc_ctx_s` is the per-transform session; `struct iproc_reqctx_s` is the per-request state carried across async chunking; `struct spu_hw` is the SPU/SPU2 function-pointer interface.
- Configuration/constants: fixed maxima such as `MAX_SPUS`, `MAX_ASSOC_SIZE`, `MAX_DIGEST_SIZE`, `HASH_CARRY_MAX`, salt sizes, and padding/status buffer lengths shape both buffer allocation and supported request sizes.
- Dependencies: includes mailbox types, crypto internal headers, and SPU/SPUM/SPU2 headers. Many fields are effectively ABI-sensitive because `cipher.c` and the SPU formatting helpers assume exact buffer sizes and alignments.
- Integration role: this header is the contract between `cipher.c` and the hardware-format/helper layers. It centralizes runtime state like mailbox channels, counters, registered algorithm bookkeeping, and SPU register bases inside `struct bcm_device_private`.
- Risks: several limits are compile-time caps rather than negotiated capabilities, so larger AAD or future algorithm expansions would require struct changes. Comments around `iproc_reqctx_s::iv_ctr` suggest drift: the field is documented as a DMAable IV buffer, while visible code primarily uses `msg_buf.iv_ctr` instead.
- Study notes: the most important reading anchors are `spu_msg_buf` for on-wire layout expectations and `spu_hw` for understanding how SPU-M and SPU2 behavior is abstracted without splitting the higher-level request code.
