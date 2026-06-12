# Research: sources/gcc/gcc/rust/rustspec.cc

## Purpose
This file implements the Rust front end's GCC driver hooks. Its main job is to rewrite the decoded command-line option array so the driver behaves correctly for Rust inputs, especially around output handling and late-added runtime options.

## Important APIs/data structures
- `lang_specific_driver(...)` is the primary entry point GCC calls to let the language front end rewrite options.
- `cl_decoded_option` arrays hold the decoded command line and are copied into a newly allocated array.
- Local bit flags `LANGSPEC`, `WITHLIBC`, and `SKIPOPT` are intended to annotate per-argument behavior, though only `WITHLIBC` is actively used here.
- `generate_option(...)` is used to synthesize `-o a.out` and `-shared-libgcc`.

## Control flow
- The function scans decoded options once to detect `-lc`, `-o`, `-static`, `-static-libgcc`, and the first `.rs` input.
- It allocates a larger replacement option array, copies the original options, suppresses the first seen `-lc` during the copy, and re-appends it later.
- If no `-o` was present, it injects one so the GCC driver combines Rust inputs instead of invoking `crab1` separately per file.
- If shared libgcc is allowed and the link is not static, it appends `-shared-libgcc`.
- `lang_specific_pre_link()` is a no-op stub and `lang_specific_extra_outfiles` remains zero.

## Dependencies
- GCC driver headers: `config.h`, `system.h`, `coretypes.h`, `tm.h`, `opts.h`, and `options.h`.
- GCC allocation and option helpers such as `XCNEWVEC`, `XNEWVEC`, and `generate_option`.

## Integration points
- Runs before actual Rust compilation, at the driver layer rather than the HIR/type-checking layer.
- Affects how multiple Rust source files and runtime libraries reach the actual Rust front end executable.

## Risks
- `args` is allocated with `XCNEWVEC`, but only `WITHLIBC` is written; the unused `LANGSPEC`/`SKIPOPT` path suggests incomplete or legacy behavior.
- Multiple `.rs` inputs are detected but not validated; comments note unresolved policy around errors or session-manager handling.
- The file assumes adding `-o a.out` is the right trigger for combined-input behavior; if GCC driver semantics change, this workaround may age poorly.

## Test/build signals
- The code is full of driver-facing conditionals rather than unit-test seams; practical validation is through front-end invocation behavior.
- Build signals include whether Rust inputs are combined, whether `-shared-libgcc` is injected, and whether explicit `-lc` ordering is preserved.
