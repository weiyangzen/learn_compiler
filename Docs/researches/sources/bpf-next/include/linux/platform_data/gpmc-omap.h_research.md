# Research: sources/bpf-next/include/linux/platform_data/gpmc-omap.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/gpmc-omap.h`
- OMAP GPMC platform-data and timing model header.
- Important symbols: `GPMC_CS_NUM`, timing structs (`gpmc_bool_timings`, `gpmc_timings`, `gpmc_device_timings`), configuration macros (burst/device-width/mux/wait-pin), `struct gpmc_settings`, per-chip-select `struct gpmc_omap_cs_data`, and top-level `struct gpmc_omap_platform_data`.
- Integration role: captures both device-facing timing requirements and controller-programming choices so the GPMC driver can compute/configure chip-select windows correctly.
- Risks/study notes: comments stress that units differ between fields and registers (ns vs ps vs cycles), which is a classic source of misprogramming. Each CS entry may point at either device timings or already-computed controller timings, so callers need a clear ownership model.
