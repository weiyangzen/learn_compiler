# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-powercap.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-powercap.c`
- Purpose: publishes OPAL powercap handles as sysfs attributes under an `opal/powercap` kobject.
- Important symbols/config: `struct powercap_attr`, `powercap_show()/store()`, `powercap_add_attr()`, `pcaps`, DT `"ibm,opal-powercap"` and child properties `powercap-min`, `powercap-max`, `powercap-current`.
- Dependencies: OPAL async token/completion APIs, sysfs groups, OF child iteration, `opal_get_powercap()` / `opal_set_powercap()`.
- Integration role: converts firmware handles from DT into per-node sysfs groups with read-only min/max and read-write current limits.
- Risks: allocation/creation error paths free memory but do not explicitly remove any already-created sysfs groups; serialized by a single mutex, so slow firmware calls block all powercap attributes.
- Study notes: the DT numeric properties are treated as firmware handles, not literal cap values.
