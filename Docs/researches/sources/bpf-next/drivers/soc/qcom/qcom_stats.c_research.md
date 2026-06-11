# Research: sources/bpf-next/drivers/soc/qcom/qcom_stats.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/qcom_stats.c`
- Purpose: debugfs-only stats driver exposing SoC sleep stats, subsystem sleep stats from SMEM, and DDR stats from memory-mapped regions, with optional AOSS sync.
- Important symbols/configuration: `struct stats_config` drives SoC behavior: `stats_offset`, `ddr_stats_offset`, record count, dynamic RPM offset handling, and whether subsystem stats live in SMEM. Compatible table distinguishes legacy RPM vs RPMh layouts.
- Dependencies: debugfs/seq_file, SMEM (`qcom_smem_get`), QMP (`qmp_get`, `qmp_send`), ARM arch timer for live accumulated sleep adjustment, and mapped stats memory.
- Integration role: read-only observability surface for platform power behavior. On newer SoCs, it triggers AOSS DDR stat synchronization before reading.
- Risks: global `qcom_stats_qmp` is process-wide, not per-device; remove path does not `qmp_put()` the acquired handle; file names are derived from raw 4-byte stat identifiers and assume sane firmware contents.
- Study notes: `qcom_soc_sleep_stats_show()` reads raw structs from MMIO, while subsystem stats are fetched lazily from SMEM each read. DDR entries multiplex two encodings in the `name` field: LPM vs frequency stats.
