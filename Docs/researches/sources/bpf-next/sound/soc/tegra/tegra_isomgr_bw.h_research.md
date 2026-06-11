# Research: sources/bpf-next/sound/soc/tegra/tegra_isomgr_bw.h

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra_isomgr_bw.h`
- Purpose: Public definitions for Tegra ADMA interconnect bandwidth management.
- Important symbols: `STREAM_TYPE` fixed at 2 for playback/capture; `struct tegra_adma_isomgr` contains mutex, ICC path, per-device bandwidth arrays, current total, and maxima.
- Dependencies: mutex, ICC path, ASoC/PCM types in implementation.
- Integration role: Shared header consumed by ADMAIF code and `tegra_isomgr_bw.c`.
- Risks: structure exposes raw pointers/integers with no encapsulation; callers must respect stream index convention.
- Study notes: APIs are lifecycle-based: register, set/reset bandwidth on stream state changes, unregister.
