# Research: sources/bpf-next/arch/x86/crypto/aria-gfni-avx512-asm_64.S

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/aria-gfni-avx512-asm_64.S`
Purpose: AVX512+GFNI 64-way ARIA backend. It scales the byte-sliced ARIA design to 64 parallel blocks using `zmm` registers and GFNI affine instructions.

Important symbols/configuration: `__aria_gfni_avx512_crypt_64way` is the shared encrypt/decrypt core; public wrappers are `aria_gfni_avx512_{encrypt,decrypt,ctr_crypt}_64way`. `aria_ark_16way`, `aria_sbox_16way_gfni`, `aria_fe_gfni`, `aria_fo_gfni`, `aria_ff_gfni` operate on sixteen byte-sliced lanes at once. CTR keystream generation is handled by `__aria_gfni_avx512_ctr_gen_keystream_64way`; it uses `add_le128` plus mask register `%k1` for 128-bit carry propagation.

Dependencies: AVX512F/VL, GFNI, Linux asm scaffolding, and ARIA context offsets. Embedded tables provide shuffle masks and GFNI affine matrices/constants.

Integration role: This is the highest-throughput ARIA backend, used by the AVX512 glue module and layered with 32-way and 16-way GFNI fallbacks for smaller chunks.

Risks: Counter generation relies on mixed scalar/vector state updates; correctness around 64-block carry boundaries is critical. `aria_sbox_8way_gfni` and `aria_sbox_16way_gfni` duplicate logic across widths, increasing maintenance burden. Output register ordering is intentionally permuted and must stay aligned with glue writers.

Study notes: Compared with the AVX2 file, the core algorithm is the same but widened: `vmovdqu64`, `vpxorq`, `vbroadcasti64x2`, mask registers, and 64-byte strides reveal the scaling strategy.
