# Research: sources/gcc/gcc/go/gofrontend/go.cc

## Purpose
- `go.cc` is the top-level driver entry point for the GCC Go frontend. It owns the singleton `Gogo` instance, wires backend configuration into that IR container, parses input files, and runs the ordered frontend pipeline from parsing through flattening and final global emission.

## Important APIs/Data Structures
- `static Gogo* gogo` is the frontend-wide IR root managed by this file.
- `go_create_gogo(const go_create_gogo_args* args)` constructs `Gogo` and applies configuration such as package path or prefix, import/embed configs, divide checks, runtime mode, escape-analysis debugging, nil-check threshold, optimization debugging, and equality-type generation.
- `go_parse_input_files(...)` is the main compilation pipeline entry point. It owns file opening, lexer/parser setup, linkname collection, and the sequence of `Gogo` passes.
- `go_write_globals()` hands off final global emission, and `go_get_gogo()` exposes the singleton IR object to other glue code.

## Control Flow
- Initialization starts in `go_create_gogo`, which asserts that no prior `Gogo` exists, constructs one from backend and linemap inputs, and copies option state from `go_create_gogo_args`.
- `go_parse_input_files` loops over each source file, resets file scope between files, opens the stream, creates `Lex` and `Parse` objects, parses the program, and accumulates `//go:linkname` directives.
- After parsing all files, it clears file scope, defines any still-needed predeclared globals, applies linkname directives, lowers builtin calls, finalizes methods, checks terminating returns, and stops the linemap.
- Semantic and transformation passes then run in a fixed order: determine types, verify types, check types, lower parse tree, and, unless syntax-only mode is requested, create function descriptors, record global initializer dependencies, remove dead code, add conversions, analyze escape, export globals, order evaluations, remove shortcuts, convert named types, build recover thunks, simplify thunk statements, write specific type functions, add write barriers, flatten, reclaim escape nodes, and dump the AST.
- `go_write_globals` is the final emission hook after the pipeline has prepared the `Gogo` state.

## Dependencies
- The file includes `go-system.h`, `go-c.h`, `go-diagnostics.h`, `lex.h`, `parse.h`, `backend.h`, and `gogo.h`.
- It depends on the C ABI struct `go_create_gogo_args`, the `Lex::Linknames` container, and many `Gogo` methods that implement the actual semantic passes.
- Diagnostics and location tracking are used directly for file-open failures through `go_fatal_error(Linemap::unknown_location(), "cannot open %s: %m", filename)`.

## Integration Points
- This file is the primary bridge from GCC driver/backend glue into the Go frontend proper through its exported `GO_EXTERN_C` entry points.
- `go-diagnostics` is used directly for fatal I/O errors and indirectly by every pass invoked here.
- `go-linemap` integration is explicit because the created `Gogo` stores a linemap and the driver stops it after parsing.
- `expressions.h` and other AST declarations are exercised indirectly through the ordered `Gogo` passes invoked here.

## Risks
- The pass order is a hard semantic dependency. Reordering steps such as lowering before type checking, escape analysis before conversion insertion, or flattening before evaluation ordering would likely produce incorrect code rather than easy-to-diagnose failures.
- The singleton `gogo` design assumes one frontend compilation context at a time. Reentrancy or parallel frontend instances in the same process would violate that assumption.
- `go_parse_input_files` returns early on `only_check_syntax`, which is correct but means downstream phases must not assume descriptor creation, export generation, or flattening has happened in syntax-only mode.
- Linkname enforcement depends on tracking whether the current file imported `unsafe`; mistakes in that per-file state would silently weaken or over-restrict directive validation.

## Test/Build Signals
- Build-time integration is strong because these exported entry points are the canonical symbols the surrounding GCC machinery calls.
- Runtime health is visible through the pass sequence itself: successful compilation of nontrivial programs requires nearly every `Gogo` phase invoked here to cooperate correctly.
- The explicit AST dump at the end and syntax-only early return provide natural integration test modes: one for full lowering/codegen preparation and one for parser/type-check-only workflows.
