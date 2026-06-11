# Research: sources/binutils-gdb/sim/common/cgen-scache.c

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-scache.c`
- Purpose: simulator execution cache management for CGEN interpreters.
- Important symbols/config: install hook `sim_install_scache`; option table for `--scache-size` and `--profile-scache`; lifecycle `scache_init`, `scache_uninstall`, `scache_flush`; PBB helpers `scache_lookup`, `scache_lookup_or_alloc`.
- Dependencies/integration: allocates per-CPU cache structures based on target implementation properties; plugs into simulator modules/options and profiling.
- Risks: comments note heuristic/default sizing, imperfect hashing, and simplistic replacement; many branches are conditioned on `WITH_SCACHE_PBB` and related build flags.
- Study notes: useful for understanding performance-oriented CGEN execution, but the BPF hand-written simulator does not use it directly.
