# Research: sources/bpf-next/arch/arm/mm/cache-tauros2.c

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-tauros2.c`
Implements Marvell Tauros2 L2 support, with dual behavior depending on whether the CPU is ARMv5-style or ARMv7-style. Important symbols are the optional pre-v7 outer-cache methods under `CONFIG_CPU_32v5`, feature bits like `CACHE_TAUROS2_PREFETCH_ON` and `CACHE_TAUROS2_LINEFILL_BURST8`, CP15 extra-features accessors, and mode detection using `processor_id`, `cpuid_scheme()`, and `read_mmfr3()`. It integrates by either populating `outer_cache` for older CPUs or only enabling the hardware when v7 hierarchical cache ops already cover runtime maintenance. Risks/study notes: mode detection is the core hazard; if the CPU personality is misread, the wrong control register path is used.
