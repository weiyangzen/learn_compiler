# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-tpiu.c

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tpiu.c`
- Purpose: CoreSight TPIU sink driver for trace-port output, with AMBA and platform/ACPI probe paths and runtime PM support.
- Important symbols: `struct tpiu_drvdata`, sink ops `tpiu_enable()/disable()`, low-level flush/stop sequence in `tpiu_disable_hw()`, probe helper `__tpiu_probe()`.
- Dependencies/integration: registers as `CORESIGHT_DEV_SUBTYPE_SINK_PORT`; depends on CoreSight clock helpers, platform-data parsing, and runtime PM for clock gating.
- Risks/study notes: `tpiu_enable_hw()` is explicitly `TODO`, so enable currently does no real programming beyond refcounting. This file is more of a framework shell plus disable/reset behavior than a complete hardware driver in the visible code.
