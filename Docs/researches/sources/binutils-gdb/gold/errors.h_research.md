# Research: sources/binutils-gdb/gold/errors.h

Source group: `group-000432-50e17de3a70a`
Grouped report: `Docs/researches/groups/group-000432-50e17de3a70a_research.md`

## `sources/binutils-gdb/gold/errors.h`
Purpose: declaration of the global `Errors` service used across gold.

Important symbols/configuration:
- `Errors` methods for fatal/fallback/error/warning/info/trace plus location-aware templated variants.
- `undefined_symbol` accepts an explicit location string rather than deriving it internally.
- State: deferred `Lock*`, `Initialize_lock`, counters, and `Unordered_map<const Symbol*, int>` for undefined-reference throttling.

Dependencies:
- `gold-threads.h`, `<string>`, `<cstdarg>`.

Integration role:
- Provides the type behind `parameters->errors()` and the per-thread-safe diagnostics contract used throughout the linker.

Risks:
- Copy/assignment disabled, reinforcing singleton-style usage.
- Thread safety only covers internal counters/maps; callers still emit messages via this single shared object.

Study notes:
- Pair with `errors.cc`; this header is the public diagnostics surface for the rest of the codebase.
