# Research: sources/bpf-next/arch/arm/mm/Kconfig

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/Kconfig`
Defines the ARM `arch/arm/mm` CPU and memory-management capability matrix: CPU families select architecture level, abort model, cache/TLB/copypage backends, CP15/MMU/MPU support, and feature toggles like `ARM_LPAE`, `SWP_EMULATE`, `KUSER_HELPERS`, outer caches, and PL310 errata workarounds. Key symbols are the `CPU_*` selectors (`CPU_ABRT_*`, `CPU_CACHE_*`, `CPU_TLB_*`, `CPU_COPY_*`, `CPU_CP15_*`) and feature gates such as `CPU_SPECTRE`, `VDSO`, `OUTER_CACHE`, `CACHE_L2X0`, `CACHE_TAUROS2`, `CACHE_UNIPHIER`. Its integration role is to drive [Makefile] object selection and the runtime ABI/behavior of abort handling, cache maintenance, endianness, DMA mappings, and security mitigations. Risks/study notes: many options encode hard architectural assumptions; some are explicitly unvalidated (`CPU_ARM1020*`), some depend on toolchain/linker quirks (`CPU_BIG_ENDIAN` blocks `LD_IS_LLD`), and several toggles materially change userspace compatibility (`ARM_THUMB`, `KUSER_HELPERS`, `SWP_EMULATE`).
