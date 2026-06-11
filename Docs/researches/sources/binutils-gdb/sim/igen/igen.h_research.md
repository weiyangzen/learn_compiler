# Research: sources/binutils-gdb/sim/igen/igen.h

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/igen.h`
- Purpose: declares the global configuration model for the entire generator and provides `INIT_OPTIONS()`.
- Important symbols: `igen_code`, `igen_nia`, `igen_gen_options`, `igen_trace_options`, `igen_module_options`, `igen_decode_options`, `igen_warn_options`, `igen_options`, and global `options`.
- Dependencies/config: encodes module prefix/suffix naming, decode overrides, SMP/icache/multi-sim behavior, warning policy, and filters.
- Integration role: every loader and emitter reads `options`; this header is the shared control plane.
- Risks/study notes: `INIT_OPTIONS()` copies global prefix/suffix settings into module-specific names, so later prefix overrides may intentionally cascade. Many booleans are plain `int`, and warning defaults are initialized via `memset(..., -1, ...)`, which relies on truthy semantics.
