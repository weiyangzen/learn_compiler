# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-tpdm.c

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tpdm.c`
- Purpose: Qualcomm TPDM source driver for programmable datasets (DSB, CMB, MCMB), with extensive sysfs configuration and optional integration-test support.
- Important symbols: dataset capability detection from `CORESIGHT_PERIPHIDR0`; dataset reset/config helpers (`tpdm_reset_datasets()`, `tpdm_enable_dsb()`, `tpdm_enable_cmb()`); source ops `tpdm_enable()/disable()`; large sysfs surface for edge detection, patterns, masks, MSRs, trace modes, timestamps, and MCMB lane selection.
- Dependencies/integration: CoreSight source registration; uses dataset/register definitions from `coresight-tpdm.h`; supports both dynamic AMBA TPDMs with MMIO and “static TPDM” platform devices configured only from firmware properties.
- Risks/study notes: most sysfs state is shadowed in memory then pushed on enable, so stale cached configuration matters. Visibility functions gate which attributes appear based on discovered dataset support and runtime MSR counts; that is the key to understanding the huge attribute tables.
