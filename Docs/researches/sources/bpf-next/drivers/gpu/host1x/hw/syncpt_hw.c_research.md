# Research: sources/bpf-next/drivers/gpu/host1x/hw/syncpt_hw.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/syncpt_hw.c`
Implements the hardware syncpoint backend: restoring state, reading wait bases, atomic loading of `min_val`, CPU increment register writes, channel assignment for syncpoint protection, and protection enablement. Dependencies are register macros and generic syncpoint state from `syncpt.h`. Integration role: concrete `host1x_syncpt_ops` behind all syncpoint management. Risks/study notes: `syncpt_load()` uses `atomic_cmpxchg` to keep `min_val` coherent under races, and wait-base support intentionally compiles out for `HOST1X_HW >= 7`.
