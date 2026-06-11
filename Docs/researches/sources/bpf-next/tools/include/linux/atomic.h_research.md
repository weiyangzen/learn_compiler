# Research: sources/bpf-next/tools/include/linux/atomic.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/linux/atomic.h`
- Userspace-facing wrapper around the selected `asm/atomic.h`, with a few extra helpers. It adds `atomic_try_cmpxchg()` and `atomic_inc_unless_negative()`, and normalizes relaxed/release names when missing.
- Integration role: kernel-style atomic API surface for tools code.
- Study note: `atomic_long_set()` is only declared here, not defined in the visible subset.
