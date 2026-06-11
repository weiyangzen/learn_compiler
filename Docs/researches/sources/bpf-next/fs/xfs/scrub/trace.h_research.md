# Research: sources/bpf-next/fs/xfs/scrub/trace.h

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/trace.h`
- Purpose: full tracepoint catalog for XFS scrub, repair, xfile-backed containers, and related live-update flows.
- Important symbols: enum export tables (`TRACE_DEFINE_ENUM`), string tables for scrub types/flags/state, event classes for scrub lifecycle/errors, scrubv activity, btree walking, xfile/xfarray usage, and a large repair-only block covering tempfiles, reaping, symlink salvage, rtbitmap repair, directory repair, etc.
- Dependencies: Linux tracepoint framework and a large set of XFS enums/types; also depends on `xchk_btree_cur_fsbno` from `trace.c`.
- Integration role: main observability/debugging interface for this subsystem, especially valuable because scrub/repair control flow is lock-heavy and retry-heavy.
- Risks: the header explicitly says these tracepoints are not a stable kernel ABI; the macro volume and type coupling make maintenance brittle if structs or enum names drift.
- Study notes: this file conceptually mirrors handler coverage in `scrub.c`; when adding a scrub type or repair path, there is often a matching tracepoint table update here.
