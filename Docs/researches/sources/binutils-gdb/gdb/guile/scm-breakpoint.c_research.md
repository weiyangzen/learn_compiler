# Research: sources/binutils-gdb/gdb/guile/scm-breakpoint.c

Source group: `group-000314-97efac4c7947`
Grouped report: `Docs/researches/groups/group-000314-97efac4c7947_research.md`

## `sources/binutils-gdb/gdb/guile/scm-breakpoint.c`
- Purpose: exposes GDB breakpoints to Guile via `<gdb:breakpoint>` smobs, with a two-phase lifecycle: `make-breakpoint` records an inert spec, `register-breakpoint!` creates the real GDB breakpoint.
- Important symbols: `breakpoint_smob` stores pending spec, GDB `breakpoint *`, breakpoint number, GC backlink, and Scheme `stop` predicate; `pending_breakpoint_scm` bridges constructor/observer timing; `breakpoint_integer_constants` exports `BP_*` and `WP_*`.
- Dependencies/integration: heavily coupled to GDB breakpoint internals (`create_breakpoint`, watchpoint wrappers, observers, `set_breakpoint_condition`, `breakpoint_set_*`); integrates Scheme stop conditions through `gdbscm_breakpoint_has_cond` and `gdbscm_breakpoint_cond_says_stop`.
- Risks/study notes: object validity is pointer-based and deletion-driven, so many APIs first gate on `bp != NULL`; `pending_breakpoint_scm` is global state and assumes synchronous creation/observer ordering; `bpscm_breakpoint_deleted` re-looks up by number instead of using `b` directly, which is called out by its own TODO.
