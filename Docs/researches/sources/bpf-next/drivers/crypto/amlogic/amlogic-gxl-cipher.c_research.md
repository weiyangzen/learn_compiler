# Research: sources/bpf-next/drivers/crypto/amlogic/amlogic-gxl-cipher.c

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/amlogic/amlogic-gxl-cipher.c`
Purpose: AES ECB/CBC execution path for the Meson GXL engine, including fallback filtering, descriptor-list construction, DMA mapping, IV preservation, and queueing through `crypto_engine`. Important symbols: `meson_cipher_need_fallback()` requires nonzero length, identical SG shape, SG counts below `MAXDESC - 3`, block-aligned lengths, and word-aligned offsets; `meson_cipher()` builds key/IV descriptors followed by data descriptors in a coherent descriptor array and submits by writing the flow base register; `meson_{skencrypt,skdecrypt}()` choose a flow and transfer to the engine. Dependencies/integration: uses `amlogic-gxl.h` descriptor format and per-flow memory from core, plus a software fallback skcipher allocated at TFM init. Risks/study notes: several early-error exits occur after DMA mapping or allocation and do not visibly unwind all prior resources, so failure-path cleanup deserves review; decrypt IV handling copies the last ciphertext block from the source SG before submission; hardware semantics are sparsely documented in comments, making the descriptor bits worth tracing carefully.
