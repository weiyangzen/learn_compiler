# Research: sources/gcc/gcc/objc/lang-specs.h

## Purpose
This header contributes Objective-C language-driver spec entries to GCC's `default_compilers` table in `gcc.cc`. Rather than implementing parser logic, it declares how the driver should interpret Objective-C source and preprocessed forms, which compiler front-end executable to invoke, and how preprocessing, PCH generation, and assembly invocation are composed for Objective-C inputs.

## Important APIs/Data Structures
- The file is a sequence of `default_compilers` initializer entries, not C++ functions or classes.
- File-type mappings:
  - `".m" -> "@objective-c"`
  - `".mi" -> "@objective-c-cpp-output"`
- Spec-name mappings:
  - `"@objective-c"`
  - `"@objective-c-header"`
  - `"@objective-c-cpp-output"`
  - deprecated `"@objc-cpp-output"`
- Spec fragments invoke `cc1obj`, `%(cpp_options)`, `%(cpp_unique_options)`, `%(cc1_options)`, `%{print-objc-runtime-info}`, `%{gen-decls}`, and `%(invoke_as)`.

## Control Flow
Driver control flow is encoded declaratively in GCC's spec mini-language. For `.m` files, the `@objective-c` spec branches first on preprocessing-only modes (`-E`, `-M`, `-MM`) and runs `cc1obj -E` with C preprocessor options. For normal compilation it rejects `traditional` preprocessing, then either performs a two-step preprocess-plus-compile path when `save-temps*` or `no-integrated-cpp` is present, or invokes integrated `cc1obj` directly otherwise. Assembly emission is delegated through `%(invoke_as)` unless `-fsyntax-only` suppresses it.

The `@objective-c-header` entry is similar but emits precompiled-header output, including `--output-pch` handling and `%V` / `%W{o*:...}` driver substitutions. The `@objective-c-cpp-output` and deprecated `@objc-cpp-output` entries cover already-preprocessed Objective-C input (`.mi`), compiling it with `cc1obj -fpreprocessed` and then optionally assembling. The deprecated alias additionally prints a warning-style notice telling users to switch to `objective-c-cpp-output`.

## Dependencies
- Integrated into `gcc.cc`'s `default_compilers` array; this file is not standalone.
- Relies on the GCC driver spec language, especially `%{...}` option conditionals and `%()` named spec substitutions.
- Depends on the Objective-C front end executable `cc1obj`.
- Uses standard driver-side spec variables such as `cpp_options`, `cc1_options`, `invoke_as`, `print-objc-runtime-info`, and `gen-decls`.

## Integration Points
- Included by the driver build to register Objective-C file extensions and spec names.
- Bridges command-line options to the Objective-C frontend and assembler without requiring separate driver code paths.
- Coordinates with PCH handling through the `@objective-c-header` entry, which means driver/PCH behavior changes elsewhere can affect these specs directly.

## Risks
- Because behavior is string-encoded, mistakes are hard to type-check. A malformed spec fragment can break Objective-C compilation at driver time rather than in normal C++ compilation.
- The header duplicates similar logic across normal, header, and preprocessed-input modes; changes to one path can easily drift from the others.
- The deprecation alias still compiles inputs, so removing or changing it has user-visible CLI compatibility consequences.
- Any changes in named driver specs like `cpp_options` or `invoke_as` can alter Objective-C behavior indirectly even if this file is unchanged.

## Test/Build Signals
- The file contributes no executable code by itself; validation comes from GCC driver tests that exercise `.m`, `.mi`, preprocessing-only flags, `save-temps`, `no-integrated-cpp`, and PCH flows.
- One explicit user-visible signal is the deprecated `@objc-cpp-output` notice, which is suitable for regression coverage.
- Traditional compilation is intentionally rejected with an embedded `%e...` fatal-spec diagnostic, giving another negative-test signal.
