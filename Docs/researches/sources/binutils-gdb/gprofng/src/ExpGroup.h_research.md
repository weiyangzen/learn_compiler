# Research: sources/binutils-gdb/gprofng/src/ExpGroup.h

Source group: `group-000467-b6b28dd2377f`
Grouped report: `Docs/researches/groups/group-000467-b6b28dd2377f_research.md`

## `sources/binutils-gdb/gprofng/src/ExpGroup.h`
- Purpose: declaration of the experiment-group container used for multi-experiment comparison.
- Important symbols/configuration: public members expose `exps`, `loadObjs`, `loadObjsMap`, `founder`, `name`, `groupId`, and static `phaseCompareIdx`; methods cover membership management and load-object comparison.
- Dependencies: `vec.h`, `Map.h`, and forward declarations for `Experiment` and `LoadObject`.
- Integration role: thin interface around a mutable aggregation object; consumers are expected to inspect fields directly as well as call helper methods.
- Risks: public mutable containers make invariants easy to break from outside the class; no explicit cache invalidation API for `loadObjs`.
- Study notes: header is minimal because most policy lives in `ExpGroup.cc`; understanding behavior requires reading the comparison heuristics there.
