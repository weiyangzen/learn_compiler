# Research: sources/gcc/gcc/testsuite/gcc.dg/fork-instrumentation.c

## Purpose
This regression ensures profile-generation instrumentation recognizes a direct `fork` call and emits the special `gcov_fork` support sequence. It is a compile-and-scan test for profiling hooks rather than a functional process-management program.

## Important APIs/Data Structures
Primary local entry points: `t`. Extern or forward-declared APIs: `fork`.

## Control Flow
The single helper `t` just calls `fork`. The substantive control flow is in the profile-generation pipeline, where GCC must recognize that call and materialize the dedicated instrumentation symbol in the emitted assembly.

## Dependencies
The file depends on the GCC DejaGnu testsuite harness to honor inline `dg-*` directives. Important build flags: `"-O0 -fprofile-generate"`. Profiling-specific directives require a compiler configuration that supports `-fprofile-generate` and the associated instrumentation hooks. Post-compile validation depends on dump, assembler, or HTML-runner directives staying compatible with GCC's emitted artifacts.

## Integration Points
It ties the C front end to the profiling instrumentation backend by checking assembly text instead of source diagnostics, so regressions in the inserted runtime hook surface immediately.

## Risks
Scan-based checks are brittle against legitimate refactors in dump formatting, builtin naming, or assembly spelling. Instrumentation hooks are target- and configuration-sensitive, so a backend rename or profiling refactor could break the assembly scan without changing source-level behavior.

## Test/Build Signals
`dg-do` requests `compile`. Post-compile validation adds 1 `dg-final` scans or runners. Feature gating includes `"-fprofile-generate"`. Build configuration of interest: `"-O0 -fprofile-generate"`.
