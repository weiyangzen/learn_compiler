# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-psr.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-psr.c`
- Purpose: exposes OPAL power-shift-ratio controls as individual sysfs files.
- Important symbols/config: `psr_show()/store()`, `psr_attrs`, `psr_kobj`, child DT properties `handle` and `label`, compatible `"ibm,opal-power-shift-ratio"`.
- Dependencies: OPAL async token APIs and power shift ratio getters/setters, sysfs file creation, OF child iteration.
- Integration role: creates `/sys/firmware/opal/psr/<label>` read-write knobs backed by OPAL async RPCs.
- Risks: one bad child property aborts init and tears down the kobject; no per-file cleanup is visible for partial success.
- Study notes: unlike powercap, there is no grouping layer; each child becomes a flat file named by DT `"label"`.
