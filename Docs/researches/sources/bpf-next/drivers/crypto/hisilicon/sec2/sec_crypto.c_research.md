# Research: sources/bpf-next/drivers/crypto/hisilicon/sec2/sec_crypto.c

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/sec2/sec_crypto.c`
Purpose: core Linux crypto API binding for HiSilicon SEC v2/v3 symmetric crypto. It implements `skcipher` and `aead` offload, request/DMA lifecycle, hardware descriptor fill, completion handling, fallback to software, and algorithm registration.

Important symbols/configuration: `sec_ctx` is the per-TFM state anchor; `sec_req_op` virtualizes request flow for BD type2 vs type3; `sec_skciphers[]` and `sec_aeads[]` are the exported algorithm tables gated by hardware bitmap. Large macro blocks define descriptor bitfields, pbuf layout, IV/MAC sizing, and retry/backlog policy.

Dependencies: kernel crypto core (`skcipher`, `aead`, authenc helpers, fallback TFMs), DMA APIs, `idr`, HiSilicon QM/QP services (`hisi_qp_send`, queue callbacks, SGL pool helpers), and descriptor/layout definitions from `sec_crypto.h` plus driver-private types from `sec.h`.

Integration role: this is the operational layer beneath `sec_main.c`. `sec_main.c` creates devices/QPs and calls `sec_register_to_crypto()`, while this file allocates per-request queue resources, maps scatterlists into SEC-specific SGL/pbuf form, fills `sec_sqe`/`sec_sqe3`, sends to hardware, and completes crypto requests.

Risks: correctness depends on many version- and mode-specific branches, especially BD2 vs BD3, AEAD CBC/CCM/GCM IV handling, and pbuf vs SGL mapping. Fallback behavior is broad and sometimes policy-driven rather than strictly error-driven, so tracing whether a request really hit hardware requires following `need_fallback`, `req_id < 0`, and `ctx->qps`. Queue/backlog and DMA cleanup paths are subtle and worth auditing for resource leaks on partial failure.

Study notes: start from `sec_skcipher_crypto()` / `sec_aead_crypto()`, then trace `ctx->req_op->process -> sec_process -> sec_request_transfer -> bd_fill -> sec_bd_send -> sec_req_cb/sec_req_cb3`. For AEAD, separately study `sec_aead_set_iv()`, `sec_auth_bd_fill_*()`, and `sec_aead_callback()` because authentication tag placement and IV updates are mode-specific.
