# Research: sources/bpf-next/include/linux/sched/sd_flags.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/sd_flags.h`
Purpose: declarative list of scheduler-domain flags plus meta-flags describing propagation and applicability rules. It is meant to be included multiple times under different `SD_FLAG` macro definitions.
Key symbols: metaflags `SDF_SHARED_CHILD`, `SDF_SHARED_PARENT`, `SDF_NEEDS_GROUPS`, and the `SD_*` declarations such as `SD_BALANCE_*`, `SD_WAKE_AFFINE`, `SD_SHARE_LLC`, `SD_NUMA`.
Integration / risks / study notes: this is effectively X-macro data, not a normal header. The comments are important because they encode topology propagation invariants that topology-building code depends on.
