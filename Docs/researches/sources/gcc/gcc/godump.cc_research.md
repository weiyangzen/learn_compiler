# Research: sources/gcc/gcc/godump.cc

## Purpose
`godump.cc` implements the `-fdump-go-spec` style machinery that emits Go-language descriptions of declarations from C headers during the GCC build/runtime-support flow. It hooks GCC debug callbacks, records macros/types/declarations, translates C type information into Go syntax, and writes a Go-facing dump used by the Go runtime support library.

## Important APIs/data structures
- `go_debug_hooks`, `real_debug_hooks`, and `go_dump_file` form the hook redirection layer.
- `queue` stores declarations/types to emit later from debug callbacks.
- `macro_hash` with `macro_hash_value` tracks seen macro definitions and their converted Go expressions.
- `godump_container` bundles emission-time state:
  `decls_seen`, `pot_dummy_types`, keyword/type/invalid hash tables, and an `obstack` for type formatting.
- `go_define` and `go_undef` process preprocessor macro lifetime.
- `go_decl`, `go_function_decl`, `go_early_global_decl`, `go_late_global_decl`, and `go_type_decl` queue visible entities.
- `go_format_type` is the core recursive C-to-Go type formatter, handling integers, floats, complexes, pointers, arrays, records/unions, and other GCC tree codes.

## Control flow
- The file wraps GCC debug hooks so normal debug processing still happens through `real_debug_hooks`, while this pass intercepts definitions/declarations and accumulates data for Go emission.
- `go_define` filters out macro functions, tokenizes object-like macro bodies, accepts only a restricted expression grammar it can translate safely, prepends underscores to referenced global names, and stores converted values in `macro_hash`; unsupported forms are emitted as `// unknowndefine ...`.
- Declaration hooks queue public non-builtin declarations and non-local type declarations for end-of-compilation processing.
- During later formatting, helper routines build identifier-safe names, artificial padding fields, forced alignment sentinels, and Go syntax fragments in an obstack.
- `go_format_type` recursively lowers GCC `tree` types to Go syntax, while tracking invalid/unrepresentable cases and recording potentially incomplete dummy types.
- The overall design defers final emission until enough declarations/types have been observed, using queued nodes and container state to avoid duplicate output and to resolve dependencies.

## Dependencies
- Includes GCC internals for trees, diagnostics, debug hooks, and storage layout: `tree.h`, `debug.h`, `stor-layout.h`, and related headers.
- Uses GC-managed containers like `vec<tree, va_gc>` and GCC hash-table APIs.
- Relies on target type layout via `layout_type` and precision/unit calculations to produce ABI-relevant Go declarations.

## Integration points
- This file is used during the GCC build/runtime pipeline, not ordinary end-user Go compilation.
- It bridges C header/debug information into Go declarations that become part of Go runtime support.
- Hook wrapping means it integrates at the compiler debug-info boundary instead of inventing a separate AST traversal API.

## Risks
- The macro translator intentionally supports only a narrow expression subset; unsupported macros degrade to comments, which may be acceptable for many headers but can silently omit useful constants.
- ABI-sensitive struct/union translation, padding insertion, and forced alignment are delicate. Mistakes here can create Go declarations that compile but do not match the underlying C layout.
- The code treats all global names as hidden by prefixing underscores; any mismatch with consumers expecting different naming conventions would be subtle.
- Because it operates through hooks and GCC `tree` internals, regressions may only surface during runtime-support generation rather than normal frontend tests.

## Test/build signals
- Successful generation of Go descriptions from target headers and successful build/use of the Go runtime support library are the main signals.
- The file emits explicit `INVALID-*` markers and `// unknowndefine` comments, which are useful diagnostic outputs for coverage gaps rather than hard failures.
- Correct struct/union layout requires target-specific validation, especially on architectures with unusual alignment or incomplete-type patterns.
