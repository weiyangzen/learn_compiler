# Research: sources/bpf-next/drivers/crypto/gemini/sl3516-ce-cipher.c

Source group: `group-001233-702daade05e1`
Grouped report: `Docs/researches/groups/group-001233-702daade05e1_research.md`

## `sources/bpf-next/drivers/crypto/gemini/sl3516-ce-cipher.c`
Cipher offload path for the Storlink/Cortina SL3516 crypto engine, currently implementing AES-ECB skcipher requests using the crypto engine framework. Important symbols are `sl3516_ce_need_fallback()` (strict SG/alignment/length gating), `sl3516_ce_cipher_fallback()`, `sl3516_ce_cipher()` (DMA map, descriptor payload preparation, ECB control block setup), and the TFM lifecycle/key setup functions. Dependencies are `sl3516-ce.h`, DMA APIs, PM runtime, crypto engine, and a software fallback skcipher; integration-wise this is the request-preparation side that hands fully described work to `sl3516_ce_run_task()` in the core file. Risks are mostly hardware-contract limitations: `MAXDESC` is tiny, source/destination SGs must match exactly, only block-aligned ECB is handled here, and request failure modes rely on correct map/unmap and descriptor accounting.
