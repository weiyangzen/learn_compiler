# Research: sources/gcc/gcc/m2/mc-boot/GmcComp.cc

## Purpose

`GmcComp.cc` is the top-level bootstrap compiler driver for `mc`. It coordinates preprocessing, initial module classification, repeated parser passes over definition/implementation/program modules, warning/error flushing between passes, and final tree emission through `decl_out`.

## Important APIs/data structures

- `currentPass`
  - Global pass-number state exposed via `mcComp_getPassNo`.
- Wrapper callback structs
  - `mcComp_parserFunction` and `mcComp_openFunction` package generated parser functions and source-opening strategies.
- Public APIs
  - `mcComp_compile(DynamicStrings_String s)`
  - `mcComp_getPassNo(void)`
- Internal orchestration helpers
  - `doCompile`, `examineCompilationUnit`, `peepInto`, `initParser`, `p1` through `p5`, `doOpen`, `openDef`, `openMod`, `pass`, `doPass`, `setToPassNo`, `init`.

## Control flow

1. `mcComp_compile` checks for a non-null source string and delegates to `doCompile`.
2. `doCompile` initializes parser state through `initParser`, which preprocesses the source, peeks into the compilation unit, sets the main module, and resets the lexical buffer.
3. The driver runs passes in order:
   - Pass 1: lexical analysis, root declarations, preprocessor effects.
   - Pass 2: type equivalence and enumeration handling.
   - Pass 3: imports, types, variables, and procedure declarations.
   - Pass 4: constant expressions.
   - Pass 5: statement/code tree construction for implementation or program modules only.
4. Each `doPass` run:
   - sets `currentPass`,
   - clears visited flags on module universes,
   - optionally parses the main module and its corresponding definition module,
   - traverses definition modules if required,
   - flushes warnings and then errors through `mcError`,
   - resets `currentPass` to zero.
5. `pass` guards each parse by node-kind predicate and visited state, opens the right source file, invokes the generated parser entry point, and closes the lexical source.
6. After pass 5, `decl_out` emits the converted C/C++ tree.

## Dependencies

- Parser passes: `Gmcp1.h` through `Gmcp5.h`.
- Source handling: `GmcPreprocess.h`, `GmcLexBuf.h`, `GmcSearch.h`, `GmcFileName.h`, `Gmcflex.h`.
- AST and traversal: `Gdecl.h`, `GsymbolKey.h`, `GmcReserved.h`.
- Diagnostics/output: `GmcError.h`, `GmcPrintf.h`, `GmcQuiet.h`, `GFIO.h`, `Glibc.h`, `GFormatStrings.h`.
- Options and names: `GmcOptions.h`, `GnameKey.h`, `GDynamicStrings.h`.

## Integration points

- This file is the main consumer of the generated parser entry points and the main producer of pass sequencing.
- It relies on `decl_*` to identify module kinds, module universes, hidden opaque handling, and final output.
- `mcLexBuf` is the shared lexical buffer reused across passes, while `mcPreprocess` supplies the actual source text to scan.
- `mcError` gates continuation between passes: warnings may continue, fatal errors halt.

## Risks

- The whole pipeline is global-state heavy: lexical state, current module, visited flags, and pass numbers must all remain synchronized.
- `openDef`/`openMod` can terminate the process directly when `exitOnFailure` is true, so missing files are fatal deep inside the driver.
- Pass ordering is fixed and semantically loaded; any change to prerequisites would ripple through all generated parsers.
- Hidden opaque handling for definition modules conditionally parses implementation modules in passes 1-4, which is easy to miss when modifying extended-opaque behavior.

## Test/build signals

- Successful end-to-end compilation of definition modules, implementation modules, and program modules is the main runtime signal.
- Multi-pass regression tests should verify that warnings flush without stopping compilation while fatal errors abort before later passes.
- Build coverage must include modules with matching `.def`/`.mod` pairs, missing module files, and extended opaque types because those paths are explicitly specialized here.
