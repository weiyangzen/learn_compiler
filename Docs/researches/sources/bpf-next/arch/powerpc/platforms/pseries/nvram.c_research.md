# Research: sources/bpf-next/arch/powerpc/platforms/pseries/nvram.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/nvram.c`
- Purpose: RTAS-backed NVRAM access and error-log partition management for pSeries.
- Important symbols/config: `pSeries_nvram_read()`, `pSeries_nvram_write()`, `pSeries_nvram_get_size()`, `nvram_write_error_log()`, `nvram_read_error_log()`, `nvram_clear_error_log()`, `clobbering_unread_rtas_event()`, `pSeries_nvram_init()`.
- Dependencies: OF `nvram` node and `#bytes`, RTAS `NVRAM_FETCH`/`NVRAM_STORE`, generic nvram partition helpers (`nvram_scan_partitions()`, `nvram_*_partition()`), `ppc_md` hooks.
- Integration role: installs platform NVRAM read/write callbacks and manages OS/RTAS/oops log partitions during boot.
- Risks: I/O is chunked through a shared 32-byte static buffer under a spinlock; error-log overwrite avoidance relies on wall-clock timing (`last_unread_rtas_event`) rather than explicit consumer acknowledgement.
- Study notes: `nvram_clear_error_log()` only flips the “already logged” flag in NVRAM; init splits into partition scan (`machine_arch_initcall`) and low-level RTAS hookup (`pSeries_nvram_init()`).
