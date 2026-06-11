# Research: sources/bpf-next/include/linux/randomize_kstack.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/randomize_kstack.h`
Hardening helper for random kernel stack offset at syscall entry. Important symbols are the `CONFIG_RANDOMIZE_KSTACK_OFFSET` gate, static key `randomize_kstack_offset`, `KSTACK_OFFSET_MAX()` entropy cap/mask, per-CPU RNG state, and `add_random_kstack_offset()` macro; risks are context misuse, stack consumption via `alloca`, and silent compile-to-nothing when the feature is disabled.
