# Research: sources/bpf-next/lib/kunit/hooks.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kunit/hooks.c`
- Purpose: always-built storage for KUnit static key state and hook table.
- Important symbols/config: `DEFINE_STATIC_KEY_FALSE(kunit_running)` and exported global `struct kunit_hooks_table kunit_hooks`.
- Dependencies: `kunit/test-bug.h`.
- Integration role: allows built-in code to check whether KUnit is active and use hook indirection even when the main framework is modular.
- Risks: storage-only file; real behavior depends on later initialization elsewhere.
- Study notes: Makefile comment explains why this object is built-in independently of the rest of KUnit.
