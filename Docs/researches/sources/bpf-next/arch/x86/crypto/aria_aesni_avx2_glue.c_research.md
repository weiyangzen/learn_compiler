# Research: sources/bpf-next/arch/x86/crypto/aria_aesni_avx2_glue.c

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/aria_aesni_avx2_glue.c`
Purpose: Linux skcipher glue for the AVX2/AES-NI ARIA backend, with optional GFNI dispatch.

Important symbols/configuration: `aria_ops` is filled at module init. `struct aria_avx2_request_ctx` stores a 32-way keystream buffer sized by `ARIA_AESNI_AVX2_PARALLEL_BLOCK_SIZE`. ECB helpers use `ECB_BLOCK` in descending width order: 32-way, then 16-way, then scalar `aria_encrypt`/`aria_decrypt`. CTR uses `kernel_fpu_begin/end` around SIMD calls and falls back to scalar block/tail processing.

Dependencies: `crypto/aria.h`, `ecb_cbc_helpers.h`, assembly entry points from `aria-avx.h`, x86 feature detection, and the skcipher walk API.

Integration role: Registers `ecb(aria)` and `ctr(aria)` with priority 500 for AVX2-capable systems. It is the runtime bridge from the crypto API to the 32-way assembler core.

Risks: Request walking mixes large SIMD chunks with scalar tail code; IV and keystream handling must remain consistent across boundaries. The file assumes 16-way functions are available too, because 32-way processing falls back to them. Module init only checks AVX/AVX2/AES/OSXSAVE; GFNI is optional and changes the function table.

Study notes: The control flow is straightforward: feature probe, populate ops, register algorithms. The real logic worth reading is `aria_avx2_ctr_encrypt`, because it shows how the assembly CTR primitive is expected to behave.
