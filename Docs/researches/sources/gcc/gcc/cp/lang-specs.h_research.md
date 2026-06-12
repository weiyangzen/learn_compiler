# Research: sources/gcc/gcc/cp/lang-specs.h

## Purpose
`sources/gcc/gcc/cp/lang-specs.h` is the C++ front-end contribution to GCC driver language-spec tables. It maps C++-related file suffixes to internal driver language tags and defines the command-spec strings the driver uses to invoke `cc1plus` for preprocessing, compilation, module/header handling, and preprocessed C++ input. Unlike `init.cc` or `lambda.cc`, this file is not semantic front-end logic; it is driver configuration data expressed as C initializers and spec strings.

## Important APIs/Data Structures
- `default_compilers`-style table entries: each `{ suffix-or-tag, spec, ... }` initializer contributes to GCC's global driver language dispatch table.
- `CPLUSPLUS_CPP_SPEC`: macro hook allowing a target or configuration to override/augment the default C++ preprocessing spec fragment; defaults to `0`.
- Language tags and suffix mappings:
  - Source suffixes such as `.cc`, `.cp`, `.cxx`, `.cpp`, `.c++`, `.C`, `.CPP`.
  - Header/module-header suffixes such as `.H`, `.hpp`, `.hp`, `.hxx`, `.h++`, `.HPP`, `.tcc`, `.hh`.
  - Module-interface suffixes such as `.ixx`, `.cppm`, `.cxxm`, `.c++m`, `.ccm`.
- Driver spec entries:
  - `@c++`
  - `@c++-header`
  - `@c++-system-header`
  - `@c++-user-header`
  - `@c++-system-module`
  - `@c++-cpp-output`
- Embedded spec variables and conditions such as `%(cpp_options)`, `%(cpp_unique_options)`, `%(cc1_options)`, `%(invoke_as)`, `%{E|M|MM:...}`, `%{save-temps*|no-integrated-cpp:...}`, `%{fmodules*:...}`, and `%{!fsyntax-only:...}`.

## Control Flow
This file encodes driver control flow declaratively through spec strings rather than C functions.

The first section maps filename suffixes to internal tags. Ordinary C++ source suffixes route to `@c++`; header-like suffixes route to `@c++-header`; preprocessed `.ii` input routes to `@c++-cpp-output`. Module-oriented suffixes such as `.ixx` and `.cppm` are currently also routed to `@c++`, leaving later driver/spec logic to decide module behavior from flags.

Each `@...` entry describes how GCC should invoke `cc1plus` under different flag combinations. The common pattern is:
- If the user requested only preprocessing or dependency generation (`-E`, `-M`, `-MM`), invoke `cc1plus -E` with the relevant preprocessor options.
- Otherwise, if `save-temps` or `no-integrated-cpp` is active, run an explicit preprocessing phase first to produce `.ii`.
- Then invoke `cc1plus` on either the preprocessed temporary or directly on the source, adding `%(cpp_unique_options)` only when integrated preprocessing is in use.
- If not in syntax-only mode, either emit assembly to `%g.s` or continue via `%(invoke_as)` depending on the language tag and module mode.

The specialized entries add mode-specific flags. `@c++-header`, `@c++-system-header`, and `@c++-user-header` inject `-fmodule-header`, `-fmodule-header=system`, or `-fmodule-header=user` during preprocessing and compilation, and they also arrange PCH output (`--output-pch`) when not doing module work. `@c++-system-module` is a special helper for `--compile-std-module`, adding `-fsearch-include-path=system`. `@c++-cpp-output` skips preprocessing entirely and feeds `-fpreprocessed` input straight to `cc1plus`.

## Dependencies
- The file is consumed by GCC driver code, specifically the `default_compilers` array logic in `gcc.cc` as stated in the header comment.
- It depends on the GCC driver spec language and its placeholder expansion machinery rather than ordinary function calls.
- It assumes the presence of the `cc1plus` executable and driver-side option bundles such as `cpp_options`, `cpp_debug_options`, `cpp_unique_options`, `cc1_options`, and `invoke_as`.
- It is coupled to module- and PCH-related command-line options (`-fmodules*`, `-fmodule-header*`, `-fdirectives-only`, `-fpreprocessed`, `--output-pch`, `-fmodule-only`).

## Integration Points
- File suffix detection in the GCC driver uses this table to decide when a path should be compiled as C++ or C++ header/module input.
- The generated spec strings integrate directly with driver option parsing and subprocess spawning for `cc1plus`.
- PCH and C++ modules workflows depend on these entries selecting the right `cc1plus` flags and output naming behavior.
- Assembly emission or assembler invocation is handed off through `-o %g.s`, `%V`, and `%(invoke_as)`, so this file affects the boundary between front-end execution and later compilation stages.

## Risks
- This file is operationally sensitive even though it is small. A one-token spec mistake can break driver invocation, temporary file handling, module compilation, or PCH generation across all C++ builds.
- The spec strings are dense and conditional, so readability is low and regressions can be introduced by small edits to `%{...}` nesting or placeholder placement.
- Module-related suffix handling is partly conventional and partly flag-driven; mismatches here can misclassify inputs or produce surprising front-end modes.
- Because the file is shared driver configuration data, regressions would be broad: they can affect all targets and all C++ users rather than a narrow semantic corner case.

## Test/Build Signals
- The strongest signal for correctness is successful end-to-end driver behavior: invoking `g++` on the mapped suffixes should reach `cc1plus` with the intended flags and outputs.
- The presence of dedicated entries for header modes, standard-system modules, and `.ii` preprocessed input implies tests likely cover command routing for PCH/module workflows in addition to ordinary compilation.
- Since behavior is encoded in driver specs, failures often surface as build orchestration problems rather than semantic compiler errors: wrong temp files, missing assembler invocation, incorrect `-fmodule-header*` mode, or broken dependency/preprocessing-only flows.
