# Research: sources/bpf-next/drivers/dma/idxd/perfmon.h

Source group: `group-001264-c46a76dfbe29`
Grouped report: `Docs/researches/groups/group-001264-c46a76dfbe29_research.md`

## `sources/bpf-next/drivers/dma/idxd/perfmon.h`
Purpose: local perfmon support header for the IDXD PMU implementation.

Important symbols/configuration:
- Conversion helpers: `event_to_pmu()`, `event_to_idxd()`, `pmu_to_idxd()`.
- Filter/event enums: `enum dsa_perf_events`, `enum filter_enc`.
- Perfmon register macros: `PERFCAP_REG`, `PERFRST_REG`, `OVFSTATUS_REG`, `PERFFRZ_REG`, `FLTCFG_REG`, `CNTRCFG_REG`, `CNTRDATA_REG`, `CNTRCAP_REG`, `EVNTCAP_REG`.
- `DEFINE_PERFMON_FORMAT_ATTR` macro generates sysfs `format/*` attributes.

Dependencies:
- Includes `linux/perf_event.h` and `registers.h`.
- Assumes `struct idxd_pmu` and `struct idxd_device` are defined by `idxd.h`.

Integration role:
- Centralizes PMU MMIO address derivation and sysfs-format boilerplate for `perfmon.c`.

Risks:
- Macros rely on `idxd->perfmon_offset` and register layout being valid; no local guards.
- Format-attribute macro uses `sprintf`, acceptable in sysfs show paths but worth noting.

Study notes:
- This file is mostly ABI surface between perf userspace encodings and hardware register fields.
