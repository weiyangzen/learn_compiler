# Research: sources/gcc/gcc/m2/mc-boot/Gmcp3.h

## Purpose

`Gmcp3.h` is an auto-generated C header that exposes the pass-3 parser entry point for GNU Modula-2's bootstrap compiler (`mc-boot`). Its leading comment states that `mcp3.def` defines the interface to the pass-3 parser, and this header publishes that interface to other translation units. The file's main role is to declare a single parsing routine, `mcp3_CompilationUnit`, and to wrap it in the portability and linkage conventions used throughout GCC and GNU Modula-2.

## Important APIs/Data Structures

- `bool mcp3_CompilationUnit(void)`: the sole public API. The comment documents that it returns `TRUE` when the input was parsed correctly enough for later compiler passes to continue. This suggests the function is both a parse driver and a coarse validity gate for the rest of the pipeline.
- `PROC_t` and `PROC`: a generic procedure-pointer typedef and wrapper struct guarded by `PROC_D`. They are not used directly by this header's exported parser routine, but they are part of the generated interface pattern and likely exist for consistency with other generated Modula-2 bootstrap headers.
- `EXTERN`: a storage-class macro that resolves to `extern` for consumers and to empty when `_mcp3_C` is defined by the implementing translation unit. This is the file's mechanism for sharing declarations between declaration and definition contexts.

## Control Flow

This header contains no executable logic, but it defines how control enters pass 3:

1. Client code includes `Gmcp3.h`.
2. The compiler or bootstrap driver calls `mcp3_CompilationUnit()`.
3. Based on the documented boolean result, the caller decides whether parsing was sufficient to allow future passes to proceed.

Within the header itself, preprocessing flow is important:

- `_mcp3_H` prevents multiple inclusion.
- `__cplusplus` enables `extern "C"` linkage for C++ consumers.
- `PROC_D` avoids redefinition of the generic procedure typedefs if sibling generated headers already defined them.
- `_mcp3_C` toggles whether `EXTERN` expands to a declaration-only form or an implementation form.

## Dependencies

- `config.h`: GCC-wide build configuration macros and platform feature settings.
- `system.h`: GCC system abstraction header; typically centralizes standard library and portability includes.
- `<stdbool.h>`: required because the exported parser API returns `bool`.

The header assumes the broader GCC/GNU Modula-2 build environment is already in place, especially for `config.h` and `system.h`, which are not standard-library headers.

## Integration Points

- Parser implementation unit: some corresponding source file compiled with `_mcp3_C` defined is expected to provide the actual definition of `mcp3_CompilationUnit`.
- Bootstrap parser pipeline: callers in the GNU Modula-2 frontend can use this function as the pass-3 entry point after earlier phases have prepared parser state and input.
- Cross-language embedding: the `extern "C"` wrapper allows the interface to be included from C++ code without symbol mangling mismatches.
- Generated-header ecosystem: the `PROC_D` and `EXTERN` patterns indicate this file is designed to coexist with other auto-generated `mc-boot` headers that share common conventions.

## Risks

- Sparse interface contract: the only documented postcondition is "correct enough to parse in future passes," which leaves error granularity, side effects, and parser-state expectations unspecified at the header level.
- Hidden dependencies on global state: because the API takes no parameters, it likely relies on external lexer/parser/compiler state. That makes call ordering and initialization requirements easy to misuse unless enforced elsewhere.
- Auto-generated source of truth: manual edits are prohibited, so fixes must be made in the generator input (`mcp3.def`) or the generation pipeline rather than in this file itself.
- Macro-coupling risk: consumers must respect `_mcp3_C` and `PROC_D` conventions; inconsistent use could cause duplicate definitions or linkage confusion in unusual build setups.

## Test/Build Signals

- The file header explicitly says it is auto-generated from `mcp3.def`, which is a strong build signal that regeneration is part of the compiler's source-generation workflow.
- Successful compilation of any consumer including this header depends on the GCC frontend environment supplying `config.h`, `system.h`, and a C99-or-later `bool` definition through `<stdbool.h>`.
- Because the API is only a declaration, meaningful behavioral validation must happen indirectly through parser or frontend tests that exercise pass 3 and check whether `mcp3_CompilationUnit()` returns success or failure under valid and invalid Modula-2 inputs.
- Link-time success is also a signal: if the implementation unit for `mcp3_CompilationUnit` is omitted or mismatched, consumers will fail during linking rather than preprocessing or compilation.
