# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-cfg-afdo.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-cfg-afdo.c`
- Purpose: Declares one preloaded ETMv4 feature (`strobing`) and one configuration (`autofdo`) for sampled tracing suited to AutoFDO workflows.
- Important symbols: `strobe_params` defines `window` and `period`; `strobe_regs` programs ETMv4 resource selectors, counters, sequencer events, and `TRCVICTLR`; `afdo_presets` provides 9 preset parameter pairs.
- Dependencies: compiled only when `CONFIG_CORESIGHT_SOURCE_ETM4X` is enabled; depends on ETMv4 register macros from `coresight-etm4x-cfg.h` and feature/config descriptor types from `coresight-config.h`.
- Integration role: exported descriptors `strobe_etm4x` and `afdo_etm4x` are consumed by the preload path in `coresight-cfg-preload.c`.
- Risks/study notes: the preset table assumes parameter ordering exactly matches feature parameter ordering; any future feature ref expansion must keep `AFDO_NR_PARAMS` and preset layout aligned.
