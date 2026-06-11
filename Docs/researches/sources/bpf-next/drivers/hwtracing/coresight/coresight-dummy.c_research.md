# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-dummy.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-dummy.c`
- Purpose: Simple DT-only dummy CoreSight source/sink driver for testing topology, trace-ID routing, and basic enable/disable plumbing.
- Important symbols: `struct dummy_drvdata` stores `traceid`; dummy source ops implement mode arbitration and fixed trace ID return; `traceid` sysfs attribute exposes the assigned source ID.
- Integration role: registers either a source (`arm,coresight-dummy-source`) or sink (`arm,coresight-dummy-sink`) based on compatible string; source trace IDs come from either a DT static ID or the global system allocator.
- Dependencies: CoreSight registration, topology platform data parsing, PM runtime, and trace-ID allocation helpers.
- Risks/study notes: sink ops are pure logging no-ops, so this driver is for plumbing tests rather than real data capture; the source frees its trace ID on probe failure and remove, which is important because IDs are globally allocated.
