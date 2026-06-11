# Research: sources/bpf-next/drivers/crypto/omap-aes.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/omap-aes.c`
Purpose: main OMAP AES platform driver for ECB/CBC/CTR skcipher modes plus GCM AEAD registration on newer hardware, with DMA/PIO execution and crypto-engine queueing. Important symbols: device list/selection, register read/write helpers, runtime PM setup, DMA start/stop paths, IRQ-driven PIO fallback, request preparation/alignment via `omap_crypto_align_sg()`, fallback threshold `aes_fallback_sz`, algorithm tables, SoC-specific pdata blocks, and platform probe/remove. Dependencies/integration: integrates with `omap-aes-gcm.c`, `omap-crypto.h`, DMAEngine, runtime PM, OF matching for OMAP2/3/4 variants, and Linux crypto engine registration for skcipher/AEAD algorithms. Risks/study notes: small requests fall back to software; GCM support only appears in the OMAP4 pdata; queue length and fallback size are runtime-tunable via sysfs; correctness depends heavily on SG alignment/copy cleanup and DMA-vs-PIO path parity.
