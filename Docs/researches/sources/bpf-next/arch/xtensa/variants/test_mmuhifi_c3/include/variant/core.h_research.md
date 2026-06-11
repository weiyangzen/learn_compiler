# Research: sources/bpf-next/arch/xtensa/variants/test_mmuhifi_c3/include/variant/core.h

Source group: `group-000960-08d1b3e6b996`
Grouped report: `Docs/researches/groups/group-000960-08d1b3e6b996_research.md`

## `sources/bpf-next/arch/xtensa/variants/test_mmuhifi_c3/include/variant/core.h`
Older Xtensa core configuration header for `test_mmuhifi_c3`. It serves the same role as the kc705 header but describes a different microarchitecture and peripheral mix.

Important symbols:
- ISA/features: `XCHAL_HAVE_WINDOWED=1`, `XCHAL_HAVE_THREADPTR=1`, `XCHAL_HAVE_BOOLEANS=1`, `XCHAL_HAVE_CP=1`, `XCHAL_HAVE_HIFI2=1`, but `XCHAL_HAVE_MAC16=0`, `XCHAL_HAVE_DIV32=0`, `XCHAL_HAVE_MUL32_HIGH=0`.
- SMP/coherency-related traits: `XCHAL_HAVE_MP_INTERRUPTS=1`, `XCHAL_HAVE_MP_RUNSTALL=1`, `XCHAL_DCACHE_IS_COHERENT=1`.
- Interrupts: only 12 total, 2 timers, no NMI, all normal interrupts at level 1, debug at level 2.
- MMU/vectors: XEA2, relocatable vectors, full PTP MMU, vector base reset virtual address `0xD0000000`.

Dependencies/integration:
- Consumed by Xtensa kernel/HAL code for this exact variant.
- Uses the same external Xtensa symbolic constants for interrupt typing and timer sentinels.

Risks/study notes:
- This is not interchangeable with the kc705 variant: different audio engine generation, interrupt layout, cache associativity, and vector addresses.
- The coherent D-cache and MP support materially affect low-level synchronization and cache-management assumptions.
- `XCHAL_HAVE_ABSOLUTE_LITERALS=1` is another architectural difference relevant to code generation.
