# Research: sources/bpf-next/fs/gfs2/glock.h

Source group: `group-003588-c33c1f08bc69`
Grouped report: `Docs/researches/groups/group-003588-c33c1f08bc69_research.md`

## `sources/bpf-next/fs/gfs2/glock.h`
- Purpose: public glock API and shared constants for lock states, lock types, request flags, async reply flags, and core helper inlines.
- Important symbols: lock types `LM_TYPE_*`, states `LM_ST_*`, request flags `LM_FLAG_*` plus `GL_*`, reply flags `LM_OUT_*`, `struct lm_lockops`, `struct gfs2_glock_aspace`, holder lifecycle helpers, `gfs2_glock_nq_init`, `glock_needs_demote`, and debug/assertion macros `GLOCK_BUG_ON`, `gfs2_glock_assert_*`.
- Dependencies: includes `incore.h` for `struct gfs2_glock`, `struct gfs2_holder`, glock flags, and operations types; includes `util.h` for assertion helpers.
- Integration role: defines the contract that higher-level code uses to acquire and release glocks, and the contract that a lock manager backend (`lm_lockops`) must satisfy.
- Risks: flag space is dense and semantically overloaded. `LM_FLAG_ANY`, `GL_EXACT`, `GL_NOCACHE`, `GL_ASYNC`, `GL_NOPID`, and `GL_NOBLOCK` materially alter queueing/grant behavior, so misuse at call sites is easy and dangerous.
- Study notes: pair this header with `glock.c`. The comments on compatibility and reply flags are the quickest way to understand later control flow.
