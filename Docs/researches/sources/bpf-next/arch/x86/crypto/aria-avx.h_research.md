# Research: sources/bpf-next/arch/x86/crypto/aria-avx.h

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/aria-avx.h`
Purpose: Shared declarations/constants for ARIA SIMD backends.

Important symbols/configuration: Parallel widths are fixed by `ARIA_AESNI_PARALLEL_BLOCKS` = 16, `ARIA_AESNI_AVX2_PARALLEL_BLOCKS` = 32, `ARIA_GFNI_AVX512_PARALLEL_BLOCKS` = 64, with matching byte sizes. It declares all AVX, AVX2, and AVX512 assembly entry points. `struct aria_avx_ops` is the runtime dispatch table used by glue modules.

Dependencies: `linux/types.h` and ARIA block size macros from included crypto headers elsewhere.

Integration role: C glue files populate `aria_avx_ops` based on CPU features, then call through it in ECB/CTR walkers. This header is the ABI contract between C and assembly.

Risks: The function-pointer table includes 16/32/64-way slots; partial initialization would break runtime dispatch. There is no compile-time guard here tying a specific glue module to a specific subset of filled function pointers.

Study notes: This file is the best map of backend surface area before diving into assembly.
