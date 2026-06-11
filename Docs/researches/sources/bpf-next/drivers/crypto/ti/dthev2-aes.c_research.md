# Research: sources/bpf-next/drivers/crypto/ti/dthev2-aes.c

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/ti/dthev2-aes.c`
Implements the TI DTHE V2 AES frontend for the kernel crypto API: skcipher `ecb/cbc/ctr/xts(aes)` plus AEAD `gcm/ccm(aes)`, all queued through `crypto_engine` and backed by MMIO register programming plus DMA. Key entry points are `dthe_aes_set_ctrl_key()`, `dthe_aes_run()`, `dthe_aead_run()`, the fallback helpers, and the `cipher_algs[]` / `aead_algs[]` registration tables; dependencies are `dthev2-common.h`, DMAEngine, scatterlists, and crypto fallback transforms. Study the explicit hardware constraints and workarounds first: CTR block-padding done in software, XTS / CTR / AEAD fallback paths, the GCM/CCM IV formatting, the AAD/data split SG preparation, and the AAD-only “HACK” reset; main risks visible here are heavy reliance on `sg_virt()` via `dthe_copy_sg()`, timeout/error paths that may leave partially processed buffers before fallback, and subtle zero-padding / IV state handling.
