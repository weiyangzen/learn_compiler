# Research: sources/bpf-next/arch/m68k/mac/misc.c

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/mac/misc.c`
Provides miscellaneous machine services: PRAM/NVRAM access over VIA/CUDA/PMU, RTC read/write, poweroff/restart paths, and a local `unmktime()` fallback for RTC conversion. Important dependencies are `cuda_*`, `pmu_*`, VIA register access, `macintosh_config->adb_type`, and CPU-specific reset logic for 68030 vs ROM reset vectors. Risks include fragile hardware command sequencing and platform-specific reset/power paths that can hang intentionally on failure.
