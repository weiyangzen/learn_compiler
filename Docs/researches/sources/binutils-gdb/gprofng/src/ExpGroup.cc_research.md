# Research: sources/binutils-gdb/gprofng/src/ExpGroup.cc

Source group: `group-000467-b6b28dd2377f`
Grouped report: `Docs/researches/groups/group-000467-b6b28dd2377f_research.md`

## `sources/binutils-gdb/gprofng/src/ExpGroup.cc`
- Purpose: groups related `Experiment` objects and derives a comparable set of `LoadObject`s for cross-experiment analysis.
- Important symbols/configuration: constructor canonicalizes `name`, allocates `exps`, initializes `groupId`, `founder`, and bumps static `phaseCompareIdx`. `append()` deduplicates by pointer and sets first experiment as `founder`. `get_founders()` filters experiments whose `founder_exp == NULL`.
- Dependencies: `Experiment`, `LoadObject`, `DbeSession`, `Vector`, `DefaultMap`, plus utility functions like `canonical_path`, `get_basename`, `dbe_strcmp`.
- Integration role: comparison/scoping layer above raw experiments. `create_list_of_loadObjects()` unions `exp->loadObjs`; `get_comparable_loadObject()` picks the corresponding object in the group using pointer identity first, then executable status, basename, platform, and for dynamic objects `uarglist`.
- Risks: `loadObjs`/`loadObjsMap` are built lazily once and never invalidated when `append()` or `drop_experiment()` mutate `exps`, so cached load-object lists can go stale; matching by basename/platform/args is heuristic and may mis-pair similarly named binaries.
- Study notes: `loadObjsMap` stores `size()` as a truthy marker rather than a zero-based index; `phaseCompareIdx` changes in ctor/dtor only, suggesting an external cache-generation mechanism not shown here.
