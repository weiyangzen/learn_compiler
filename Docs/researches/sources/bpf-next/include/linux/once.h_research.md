# Research: sources/bpf-next/include/linux/once.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/once.h`
- One-time execution helper built on static keys. Intended for fast-path “run initialization exactly once” semantics.
- Important symbols/config: internal helpers `__do_once_*`, macros `DO_ONCE()`, `DO_ONCE_SLEEPABLE()`, and convenience wrappers `get_random_once()` / `get_random_sleepable_once()`. Each call site gets its own static `___done` and `___once_key`.
- Dependencies/integration: relies on jump labels/static keys, module ownership (`THIS_MODULE`), and context-specific start/done helpers.
- Risks/study notes: comment explicitly warns that two separate `DO_ONCE()` call sites are independent; shared one-time behavior requires a common wrapper function. There are distinct atomic/non-sleepable and sleepable variants, so context misuse matters.
