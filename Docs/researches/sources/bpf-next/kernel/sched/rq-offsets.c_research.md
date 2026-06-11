# Research: sources/bpf-next/kernel/sched/rq-offsets.c

Source group: `group-003934-f373168ff8fe`
Grouped report: `Docs/researches/groups/group-003934-f373168ff8fe_research.md`

## `sources/bpf-next/kernel/sched/rq-offsets.c`
Purpose: tiny build-time offset generator for scheduler ABI/tooling consumers.

Important symbols/configuration:
- `#define COMPILE_OFFSETS` enables `DEFINE(...)` emission patterns from kbuild headers.
- Emits `RQ_nr_pinned = offsetof(struct rq, nr_pinned)` from `main()`.

Dependencies:
- Includes `<linux/kbuild.h>`, `<linux/types.h>`, and local `sched.h`.
- Depends on kbuild’s offset-generation convention rather than runtime behavior.

Integration role:
- Supplies generated constant offsets for external assembly/BPF/tooling code that needs stable access to selected `struct rq` fields at build time.

Risks:
- Extremely sensitive to `struct rq` layout changes; generated consumers must be rebuilt with the matching kernel source.
- Only the visible offset is exported here; broader ABI expectations live elsewhere.

Study notes:
- This file is not scheduler logic; it is scheduler-structure metadata generation.
