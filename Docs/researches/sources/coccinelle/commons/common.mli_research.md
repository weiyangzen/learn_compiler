# Research: sources/coccinelle/commons/common.mli

## Purpose
`common.mli` defines the public contract for the large `Common` utility module. It exposes the shared types, exceptions, flags, helper functions, and mini-frameworks that scripts and other `commons` modules consume without needing to inspect `common.ml`.

## Important APIs/data structures
- Public flags and globals: `debugger`, `profile`, `verbose_level`, `save_tmp_files`, `disable_pr2_once`, `print_to_stderr`, `_chan_pr2`.
- Public utility namespaces: `BasicType` for type aliases and `Infix` for `(+>)`, `(=~)`, `(==~)`.
- Core contracts for logging/profiling/testing: `pr*`, `pr2*`, `profile_code*`, `example*`, regression-score APIs.
- Command-line abstractions: `arg_spec_full`, `cmdline_options`, `options_with_title`, `cmdline_actions`, `action_spec`.
- Shared abstract data shapes: `filename`, `dirname`, `'a gen`, `'a matrix`, `'a set`, `('a,'b) assoc`, `'a stack`, `'a undo_stack`, `'a tree`, `('a,'b) scoped_h_env`, `parse_info`, `diff`, `vector`, `pixel`, etc.
- Resource and process wrappers: `with_open_outfile`, `timeout_function`, `new_temp_file`, `exn_to_real_unixexit`, cache functions, and `main_boilerplate`.

## Control flow
- The interface is organized by subsystem rather than by dependency order: flags, debugging, profiling, tests, persistence, control, environment, CLI handling, primitive types, strings/regex/files, collections, parsing, scope handling, graphics/diff utilities, and cache helpers.
- It documents the intended lifecycle of certain features:
  - module-load side effects initialize randomness and GC stack settings;
  - `Timeout` and `UnixExit` must be allowed to bubble up;
  - `main_boilerplate` performs cleanup around user `main` functions;
  - cache APIs compute once and reuse persisted marshal output across runs.
- The `.mli` also signals which helpers are wrappers over OCaml libraries versus higher-level conventions layered by this codebase.

## Dependencies
- Exposed types and signatures rely on `Arg`, `Unix`, `Marshal`, `Buffer`, `Format`, `Hashtbl`, `Str`, and `Set`/`Map`-based modules.
- Many signatures mention `Dumper` behavior indirectly through debugging/test helpers even though the interface does not expose the module itself.
- `execute_and_show_progress` explicitly depends on an external registration step from another compilation unit.

## Integration points
- Downstream modules compile against this file to use `Common` without depending on implementation details.
- The interface is the bridge between generic infrastructure and specialized modules such as parsers, graph printers, CLI entrypoints, and regression harnesses.
- `ograph_extended` and `ograph_simple` consume public types like `Common.filename`, `spf`, and outfile wrappers indirectly via the implementation constrained by this interface.

## Risks
- The interface is extremely broad, so any signature change has a large compatibility surface.
- Many exposed values are mutable globals rather than opaque accessors, making misuse by clients easy.
- The `.mli` preserves many partial functions and exception-raising APIs; it advertises power more than safety.
- Since side effects occur at module initialization, seemingly harmless linking or loading changes can alter runtime behavior.

## Test/build signals
- The interface itself documents self-test hooks such as `test_all`, regression-score helpers, and QuickCheck-style generators.
- Comments explain expected build composition: `Common` is meant to support standalone scripting and optional extra libraries.
- Presence of many compatibility and wrapper signatures suggests the module is a foundational build dependency for a large portion of the Coccinelle sources.
