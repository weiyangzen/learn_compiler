# Research: sources/gcc/gcc/d/dmd/globals.h

## Purpose
Defines the front-end's global configuration surface: diagnostics modes, command-line options, output targets, source locations, integer aliases, and the singleton `Global global` state that other DMD/GDC components read during parsing, semantic analysis, and code generation.

## Important APIs/data structures
`Param` is the dense option bag for compilation behavior, feature previews, runtime usage, output files, linker inputs, and checking modes. `Global` stores process-wide counters, version/debug identifiers, import paths, file management hooks, gagged-error accounting, and `preprocess` callback state. `Loc` and `SourceLoc` abstract source position formatting and delayed lookup. `Output`, `Verbose`, `Help`, `ImportPathInfo`, `CompileEnv`, and `structalign_t` break out focused configuration domains.

## Control flow
This header is declarative, but its fields define several critical flows: command-line parsing fills `Global.params`, semantic/codegen passes consult those flags, and diagnostics route through `Global.errorSink` while respecting gagging via `startGagging`, `endGagging`, and `increaseErrorCount`. `Loc::set` configures how later error printing formats positions.

## Dependencies
Pulls in D compatibility and floating-point support from `root/dcompat.h` and `root/ctfloat.h`, output buffering and identifier tables from `common/outbuffer.h` and `common/charactertables.h`, path support from `root/filename.h`, and compiler metadata from `compiler.h`.

## Integration points
Nearly every front-end header in this subset includes `globals.h`. `json.h`, `hdrgen.h`, `target.h`, `mtype.h`, and `typinf.h` all consume enums or structs from here. Backend bridges such as `expr.cc` read `global.params` to decide whether GC, assertions, or bounds checks are available.

## Risks
`Global` is mutable singleton state, so feature interactions are broad and order-sensitive. The many `d_bool` flags and version-specific typedef branches make ABI drift and configuration regressions easy. `Loc` hides indexing behind a compact handle, so mismatched initialization could surface as misleading diagnostics rather than obvious crashes.

## Test/build signals
Build signals are mostly compile-time: many downstream headers cannot compile without the enums and typedefs here. Runtime signals come from diagnostics formatting, option-dependent code paths in `expr.cc`, and emitted outputs such as JSON, docs, headers, and dependency files controlled through `Param` and `Output`.
