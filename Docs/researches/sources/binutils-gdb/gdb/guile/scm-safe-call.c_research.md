# Research: sources/binutils-gdb/gdb/guile/scm-safe-call.c

Source group: `group-000315-dfe5c5076686`
Grouped report: `Docs/researches/groups/group-000315-dfe5c5076686_research.md`

## `sources/binutils-gdb/gdb/guile/scm-safe-call.c`
- Purpose: centralizes “safe” entry into Guile from GDB, catching exceptions, optionally printing stacks immediately or returning wrapped `<gdb:exception>` objects for deferred handling.
- Important symbols: `gdbscm_with_guile` is the high-level wrapper for command-style execution; `gdbscm_call_guile` returns Scheme results or exception smobs; `gdbscm_safe_call_{0..4}` and `gdbscm_safe_apply_1` are arity-specific helpers; `gdbscm_safe_eval_string`, `gdbscm_safe_source_script`, and `gdbscm_enter_repl` are user-facing utilities.
- Dependencies/integration: built on Guile `scm_with_guile`, `scm_c_catch`, stack capture APIs, and GDB’s exception printing/wrapping helpers. Other Guile bridge files rely on these wrappers to call Scheme callbacks without crashing GDB.
- Risks: comments emphasize continuation barriers, but the current build path uses `scm_with_guile` and leaves `scm_c_with_continuation_barrier` disabled under `#if 0`; if continuation capture matters, this file is where that contract would need revalidation.
- Study notes: “printing” and “recording” exception flows are separate; `ok_excps`/`excp_matcher` let some exception classes bypass the extra `gdb:with-stack` wrapping; relative script paths are normalized to absolute paths before `scm_c_primitive_load_path`.
