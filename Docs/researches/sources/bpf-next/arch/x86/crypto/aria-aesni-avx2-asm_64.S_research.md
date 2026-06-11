# Research: sources/bpf-next/arch/x86/crypto/aria-aesni-avx2-asm_64.S

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/aria-aesni-avx2-asm_64.S`
Purpose: AVX2 32-way ARIA block/CTR implementation for x86-64, with both AES-NI-based S-box emulation and GFNI-based fast paths. It exposes encrypt/decrypt/CTR entry points for 32 parallel blocks and internal helpers for shared round logic.

Important symbols/configuration: `__aria_aesni_avx2_crypt_32way` is the main 32-block core; `aria_aesni_avx2_{encrypt,decrypt,ctr_crypt}_32way` are public wrappers; `__aria_aesni_avx2_gfni_crypt_32way` and `aria_aesni_avx2_gfni_*` are GFNI variants. Round structure is encoded by macros `aria_fo`, `aria_fe`, `aria_ff` and GFNI counterparts. `ARIA_CTX_rounds(CTX)`, `ARIA_CTX_enc_key(CTX)`, `ARIA_CTX_dec_key(CTX)` come from generated offsets. Data layout is byte-sliced through `byteslice_16x16b`/`debyteslice_16x16b`; CTR uses `__aria_aesni_avx2_ctr_gen_keystream_32way`.

Dependencies: Linux asm linkage/frame macros, x86 vector ISA, AES instructions, optional GFNI, and ARIA context layout from `asm-offsets.h`. The AES-NI S-box path depends on embedded shuffle/affine tables in `.rodata`.

Integration role: This is the low-level engine called by the AVX/AVX2/AVX512 glue drivers. CTR mode here only generates/encrypts keystream blocks; higher-level C glue manages request walking and tail handling.

Risks: Highly macro-dense register choreography is fragile; output register ordering is non-obvious and must match glue `write_output` usage exactly. CTR carry handling splits into fast and overflow-safe paths, so counter update bugs would be subtle. The AES-NI and GFNI paths must stay behaviorally identical across 12/14/16-round ARIA.

Study notes: Trace data flow in three phases: `inpack16_pre/post` load+byteslice, round macros mutate two 8-way halves via temporary memory, then `debyteslice_16x16b` restores block order. The S-box implementation is easier to read by comparing `aria_sbox_8way` and `aria_sbox_8way_gfni` side by side.
