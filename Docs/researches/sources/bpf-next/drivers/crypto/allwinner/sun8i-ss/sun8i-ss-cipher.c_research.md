# Research: sources/bpf-next/drivers/crypto/allwinner/sun8i-ss/sun8i-ss-cipher.c

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ss/sun8i-ss-cipher.c`
Purpose: SS symmetric cipher datapath for AES/3DES ECB/CBC, including fallback policy, IV staging, DMA SG mapping, and per-request execution through the SS core. Important symbols: `sun8i_ss_need_fallback()` enforces block-size, SG-count, alignment, and identical source/destination SG layout constraints; `sun8i_ss_setup_ivs()` precomputes IVs per SG chunk for decrypt and preserves the next IV; `sun8i_ss_cipher()` maps key/IV/data and fills `sun8i_cipher_req_ctx`; `sun8i_ss_sk{en,de}crypt()` choose fallback or queue to `crypto_engine`. Dependencies/integration: depends on `sun8i-ss.h` request/flow layout, `sun8i_ss_run_task()` for register programming, runtime PM held at TFM lifetime, and per-flow scratch buffers allocated by core. Risks/study notes: many hardware constraints force fallback on fragmented requests; IV handling is subtle because decrypt needs per-segment previous ciphertext; key material lives in dynamically allocated memory until TFM exit.
