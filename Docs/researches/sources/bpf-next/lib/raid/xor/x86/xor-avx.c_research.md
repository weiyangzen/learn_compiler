# Research: sources/bpf-next/lib/raid/xor/x86/xor-avx.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/x86/xor-avx.c`
- x86 AVX backend using `ymm` registers and 512-byte loop bodies generated from `BLOCK16()` macro expansion.
- `xor_avx_{2..5}` are wrapped into `xor_gen_avx_inner()` and exposed as `xor_block_avx`, with `kernel_fpu_begin/end` guarding use. Risk: selection only checks `AVX` and `OSXSAVE` in `xor_arch.h`, while the code assumes aligned `vmovdqa` accesses and no tail bytes.
