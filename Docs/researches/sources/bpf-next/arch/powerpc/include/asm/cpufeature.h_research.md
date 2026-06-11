# Research: sources/bpf-next/arch/powerpc/include/asm/cpufeature.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/cpufeature.h`
Purpose: module-loader-visible CPU feature numbering layered on top of `cputable.h` user feature bits. It lets modules declare required architectural capabilities by index.
Key symbols/config: `MAX_CPU_FEATURES`, `PPC_MODULE_FEATURE_VEC_CRYPTO`, `PPC_MODULE_FEATURE_P10`, `cpu_have_feature()`.
Integration/risk/study: This is separate from kernel-internal `CPU_FTR_*`; it uses user-visible feature bitmaps. Keeping indices synchronized with `cputable.h` is the explicit maintenance concern.
