# Research: sources/bpf-next/kernel/kcsan/kcsan.h

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kcsan/kcsan.h`
- Purpose: internal shared declarations for the KCSAN runtime and reporting code.
- Important symbols/configuration: `KCSAN_CHECK_ADJACENT`, `NUM_SLOTS`, globals `kcsan_enabled`, `kcsan_udelay_*`, counter enum `kcsan_counter_id`, reporting APIs, and `enum kcsan_value_change`.
- Dependencies: public `linux/kcsan.h` and scheduler/task types.
- Integration role: common contract between `core.c`, `debugfs.c`, and `report.c`.
- Risks: enum meanings are baked into reporting and filtering logic; changing them without coordinated updates would be dangerous.
- Study notes: this header is the semantic map for the runtime: counters, value-change states, and report entrypoints all originate here.
