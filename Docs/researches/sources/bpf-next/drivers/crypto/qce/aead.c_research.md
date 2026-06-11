# Research: sources/bpf-next/drivers/crypto/qce/aead.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/aead.c`
- Purpose: AEAD frontend for Qualcomm CE, covering authenc(HMAC+CBC) and AES-CCM/RFC4309 with DMA-backed async execution and software fallback.
- Important symbols/configuration: AEAD registration table `aead_def[]`; request/context handling in `qce_aead_reqctx`; CCM helpers for AAD formatting and nonce construction; completion path `qce_aead_done()` that appends or verifies tags.
- Main flow: `qce_aead_crypt()` sets flags and fallback policy, queued requests are handled by `qce_aead_async_req_handle()`, which prepares source/destination SG tables, maps DMA, starts BAM transfers, and kicks hardware through `qce_start()`.
- Dependencies: QCE core/common/dma layers, Linux AEAD API, GCM/authenc/CCM helpers, DES/AES key validators, scatterwalk SG helpers.
- Integration role: exposes CE-backed AEAD algorithms and bridges hardware limitations by diverting unsupported cases such as AES-192 CCM or duplicate 3DES subkeys to fallback.
- Risks/study notes: resource ownership differs significantly between CCM and non-CCM paths; `need_fallback` is stored in transform context, so request-time toggling must be reset carefully; decrypt tag verification for non-CCM is software `memcmp`, so timing behavior is not hardened here.
