# Research: sources/bpf-next/drivers/crypto/atmel-aes.c

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/atmel-aes.c`
- Purpose: full Atmel AES accelerator driver implementing async skcipher (`ecb/cbc/ctr/xts`) and AEAD (`gcm`, optional `authenc(hmac(...),cbc(aes))`) with CPU, PDC/DMA, and crypto-queue scheduling paths.
- Important symbols/configuration: `atmel_aes_dev` holds queue state, DMA channels, bounce buffer, tasklets, and capability bits; `atmel_aes_base_ctx` plus specialized CTR/GCM/XTS/authenc contexts encode per-algorithm behavior; capability detection comes from `AES_HW_VERSION` and gates GCM/XTS/authenc registration.
- Dependencies: Linux crypto skcipher/aead APIs, DMAengine, scatterwalk, clock/IRQ/platform glue, `atmel-aes-regs.h`, and optional `atmel-authenc.h` SHA cooperation.
- Integration role: top-level hardware AES provider for Atmel SoCs, exposing multiple algorithms under `/proc/crypto` and coordinating with the separate Atmel SHA driver for SPLIP-style authenticated encryption.
- Risks: queueing is single-device and stateful, so correctness depends on `dd->flags`, `dd->resume`, and `dd->is_async` transitions; alignment adjustment temporarily mutates SG lengths in-place and must be restored correctly; GCM has multiple staged subflows and a documented hardware corner case when both message and AAD are empty; authenc relies on cross-device coordination with SHA ownership flags.
- Study notes: the major architectural split is CPU path vs DMA path chosen by `ATMEL_AES_DMA_THRESHOLD`, with CTR and GCM layering additional fragmentation/state machines on top; XTS uses hardware tweak support but falls back for ciphertext stealing cases where length is not block-aligned.
