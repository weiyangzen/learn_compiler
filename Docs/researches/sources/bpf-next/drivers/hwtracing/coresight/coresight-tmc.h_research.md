# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-tmc.h

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tmc.h`
- Purpose: shared register definitions, capability bits, data structures, and inline helpers for TMC ETB/ETF/ETR drivers.
- Important symbols: TMC register offsets (`TMC_RSZ`, `TMC_STS`, `TMC_AXICTL`, `TMC_FFCR`), capability bits (`TMC_ETR_SG`, `TMC_ETR_AXI_ARCACHE`, `TMC_ETR_SAVE_RESTORE`), `struct tmc_drvdata`, `struct etr_buf`, `struct tmc_sg_table`, `struct tmc_crash_metadata`, `TMC_REG_PAIR()` accessors for `rrp/rwp/dba`.
- Dependencies/integration: consumed by ETR/ETF/ETB implementations; depends on CoreSight access helpers (`csdev_access_relaxed_*`), DMA, IDR, refcounting, and CRC helpers for crash metadata.
- Risks/study notes: this header is the ABI-like contract across TMC source files, especially the layout of `tmc_drvdata` and `etr_buf_operations`. Crash metadata CRC calculation intentionally includes data starting at `crc32_tdata`, so field order matters.
