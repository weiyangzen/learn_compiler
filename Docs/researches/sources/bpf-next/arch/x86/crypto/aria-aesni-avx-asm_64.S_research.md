# Research: sources/bpf-next/arch/x86/crypto/aria-aesni-avx-asm_64.S

Source group: `group-000903-59df2e3c82ea`
Grouped report: `Docs/researches/groups/group-000903-59df2e3c82ea_research.md`

## `sources/bpf-next/arch/x86/crypto/aria-aesni-avx-asm_64.S`
- Purpose: AVX-based 16-way parallel ARIA implementation for 64-bit x86, with both AES-instruction-assisted and GFNI-assisted S-box paths, plus 16-way CTR keystream generation/crypt.
- Important symbols/config: heavy macro layer for byte-slicing and transpose (`byteslice_16x16b`, `debyteslice_16x16b`, `transpose_4x4`), round structure (`aria_fo`, `aria_fe`, `aria_ff` and `*_gfni` variants), ARK/S-box/diffusion helpers, and entry points `aria_aesni_avx_{encrypt,decrypt}_16way`, `aria_aesni_avx_gfni_{encrypt,decrypt}_16way`, `aria_aesni_avx_{,gfni_}ctr_crypt_16way`.
- Dependencies/integration: includes `<linux/linkage.h>`, `<linux/cfi_types.h>`, `<asm/asm-offsets.h>`, and uses `ARIA_CTX_*` offsets from generated asm offsets. It assumes an external ARIA context layout and round-count field but does not define them here.
- Implementation role: converts 16 scalar ARIA blocks into a byte-sliced form, runs parallel rounds using SIMD-friendly boolean/affine transforms, then de-byteslices back. CTR mode generates 16 incremented IV blocks in big-endian form, encrypts them, XORs with source, and updates the IV in place.
- Risks/study notes: this is the densest file in the set. Correctness depends on the byte-slice packing/unpacking macros, not just the round macros. The GFNI and non-GFNI paths share the same surrounding structure but differ in S-box realization, so differential review of `aria_sbox_8way` vs `aria_sbox_8way_gfni` is the key study path.
