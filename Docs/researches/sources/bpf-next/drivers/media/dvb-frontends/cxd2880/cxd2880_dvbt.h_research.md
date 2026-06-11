# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_dvbt.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_dvbt.h`
Declares DVB-T-specific enums for constellation, hierarchy, code rate, guard interval, mode, and profile, plus the parsed TPS payload struct `cxd2880_dvbt_tpsinfo`. This is pure type/schema definition consumed by tuning and monitor code. Integration role is important because monitor paths decode raw register fields directly into these enums. Study note: reserved enum values are preserved explicitly, so callers should not assume every enum value is valid for higher-level logic.
