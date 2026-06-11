# Research: sources/bpf-next/include/soc/mscc/ocelot_qsys.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/mscc/ocelot_qsys.h`
- Purpose: register field definitions for the Ocelot QSYS egress scheduler/queue system.
- Important symbols: queue and scheduler config macros such as `QSYS_SE_CFG_*`, `QSYS_SE_CONNECT_*`, `QSYS_CIR_CFG_*`, `QSYS_EIR_CFG_*`, `QSYS_PREEMPTION_CFG_*`, `QSYS_TAG_CONFIG_*`, and TSN/TAS parameter/status registers.
- Dependencies: implicit `BIT()`/`GENMASK()` availability.
- Integration role: used by shaping, scheduling, preemption, timed-frame, TAS, and queue resource management code.
- Risks: scheduler topology is encoded through indices and counts only, so off-by-one or wrong-base calculations in call sites can silently miswire queue trees.
- Study notes: organize by features: port mode/statistics, resource/RED shaping, scheduler element tree, preemption/MM, and TAS/gate-control support.
