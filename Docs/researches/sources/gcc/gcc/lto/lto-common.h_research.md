# Research: sources/gcc/gcc/lto/lto-common.h

## Purpose
`lto-common.h` is the narrow public header exposing the core LTO-reader entrypoints and a small set of shared globals to other LTO-specific compilation units such as `lto-dump.cc` and `lto-lang.cc`.

## Important APIs/data structures
- `void lto_fe_init (void);`
  Initializes the LTO frontend/reader environment before object loading.
- `void read_cgraph_and_symbols (unsigned, const char **);`
  Reads object files, symbol tables, declarations, and summaries into the in-memory LTO world.
- `void print_lto_report_1 (void);`
  Prints the internal LTO statistics report.
- `extern tree lto_eh_personality_decl;`
- `extern GTY(()) vec<tree, va_gc> *tree_with_vars;`
- `extern tree first_personality_decl;`
  These globals expose state shared between loader, language hook layer, and later consumers.

## Control flow
The header contains declarations only. Runtime control flow appears in the corresponding implementation file, but the intended usage order is visible: initialize with `lto_fe_init`, then ingest input with `read_cgraph_and_symbols`, and optionally print statistics with `print_lto_report_1`.

## Dependencies
- The declarations depend on GCC’s `tree` type and GGC vector templates already being visible before inclusion.
- `GTY(())` on `tree_with_vars` indicates the header participates in GCC’s garbage-collected object graph conventions.

## Integration points
- `lto-dump.cc` uses these declarations directly to bootstrap its object-analysis path.
- `lto-lang.cc` includes the header to wire the frontend personality and initialization hooks into the fake GNU GIMPLE language frontend.
- Any LTO-specific pass that needs the shared EH personality or deferred decl-fixup vector can reference the exported globals through this header.

## Risks
- The header is intentionally thin; the main risk is not type complexity but hidden coupling. Callers depend on implementation details such as global state lifetime and initialization order that are not encoded in the interface itself.
- Since the declarations expose globals, accidental misuse before `lto_fe_init` or after cleanup can lead to subtle state assumptions.

## Test/build signals
- Successful compilation of `lto-dump.cc`, `lto-lang.cc`, and other LTO units against this header is the basic build signal.
- Runtime sanity is mostly exercised indirectly: if `lto_fe_init` and `read_cgraph_and_symbols` are called in the wrong order, the downstream loader path tends to fail loudly.
