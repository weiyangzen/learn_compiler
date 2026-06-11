# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-cti.h

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-cti.h`
- Purpose: Shared CTI register definitions, driver structs, enums, and internal helper prototypes.
- Important symbols: programming register offsets (`CTICONTROL`, `CTIINEN`, `CTIOUTEN`, `CTIGATE`, `ASICCTL`), integration registers, and management registers; config/data structures `cti_trig_grp`, `cti_trig_con`, `cti_device`, `cti_config`, `cti_drvdata`.
- Integration role: common contract between CTI core, platform parser, and sysfs implementation.
- Dependencies: CoreSight core types, sysfs types, and `coresight-priv.h`.
- Study notes/risk: `CTIINOUTEN_MAX` caps driver-side arrays at 32 even if hardware advertises more; `cti_is_active()` is a thin refcount test and not a hardware read.
