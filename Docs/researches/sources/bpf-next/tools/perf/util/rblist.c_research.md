# Research: sources/bpf-next/tools/perf/util/rblist.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/rblist.c`
- Purpose: generic ordered container built on Linux `rb_root_cached`.
- Important symbols: `rblist__add_node()`, `rblist__remove_node()`, `rblist__find()`, `rblist__findnew()`, `rblist__init/exit/delete()`, `rblist__entry()`.
- Dependencies/config: requires user-provided callbacks for compare/new/delete; uses kernel rb-tree helpers.
- Integration role: reusable base for perf-specific associative/ordered collections that want cached-leftmost behavior and uniform lifecycle helpers.
- Risks: duplicate inserts return `-EEXIST`; node allocation/deletion semantics are entirely delegated, so callback bugs corrupt container; no locking.
- Study notes: `__rblist__findnew()` combines lookup and optional creation, minimizing duplicated tree-walk logic.
