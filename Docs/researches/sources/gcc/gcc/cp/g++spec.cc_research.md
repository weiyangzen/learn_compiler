# Research: sources/gcc/gcc/cp/g++spec.cc

## Purpose
`g++spec.cc` is the C++-specific GCC driver hook. It inspects decoded command-line options and rewrites them so the driver invokes the C++ frontend correctly, links the appropriate runtime libraries, and optionally injects standard module compilation inputs.

## Important APIs/Data Structures
- Driver entry point: `lang_specific_driver(struct cl_decoded_option **, unsigned int *, int *)`.
- Stub pre-link hook: `lang_specific_pre_link`.
- Option-flag bits: `LANGSPEC`, `MATHLIB`, `WITHLIBC`, `SKIPOPT`, `EXPERIMENTAL`.
- Runtime library selection enum: `stdcxxlib_kind` with `USE_LIBSTDCXX` and `USE_LIBCXX`.
- Driver option buffers: `cl_decoded_option`, `generate_option`, `generate_option_input_file`, and the `args` side array that tags existing arguments.

## Control Flow
- `lang_specific_driver` begins by scanning the decoded option array once to infer high-level behavior:
  - whether profiling flags were seen,
  - whether linking will happen at all,
  - whether `libstdc++`/`libc++` is needed and whether it must be static,
  - whether explicit `-lm`/`-lc` already exist,
  - whether `-fcontracts` requires `-lstdc++exp`,
  - whether `--compile-std-module` should synthesize module-related inputs,
  - whether plain `.c`, `.i`, or `.h` inputs should be forced through `cc1plus`.
- It then computes the size of a replacement option vector, accounting for inserted `-x` wrappers, runtime libraries, module inputs, math/time/libc repositioning, and `-shared-libgcc`.
- In the second pass it copies options into the new array while:
  - delaying `-lm` and `-lc` until after runtime library insertion,
  - expanding `--compile-std-module` into a sequence of `-x c++-system-header`, `bits/stdc++.h`, `-x c++-system-module`, `bits/std.cc`, `bits/std.compat.cc`, and a trailing `-x none`,
  - wrapping eligible source/header files in temporary `-x c++`, `-x c++-cpp-output`, or `-x c++-header` markers.
- After copying user options, it appends the chosen C++ runtime libraries:
  - `stdc++exp` when needed for experimental features,
  - `libc++` and optionally `libc++abi` when `-stdlib=` selects libc++,
  - otherwise `libstdc++`,
  - optional target-specific static runtime library and linker static/dynamic toggles when supported.
- Finally it restores deferred `-lm`, `-lrt`, and `-lc` in the correct order, appends `-shared-libgcc` when appropriate, and updates the caller's option array/count/library count.
- `lang_specific_pre_link` and `lang_specific_extra_outfiles` are placeholders for the C++ driver path and currently do nothing.

## Dependencies
- GCC driver/core headers: `tm.h`, `opts.h`, plus `config.h`, `system.h`, `coretypes.h`.
- Target-configuration macros such as `ENABLE_SHARED_LIBGCC`, `HAVE_LD_STATIC_DYNAMIC`, `LD_STATIC_OPTION`, and runtime library name macros (`LIBSTDCXX`, `LIBCXX`, `LIBCXXABI`, `MATH_LIBRARY`).

## Integration Points
- Runs inside the GCC driver, before frontend execution and linking.
- Coordinates with option definitions from `c.opt`/driver tables, including `OPT_stdlib_`, `OPT_static_libstdc__`, `OPT__compile_std_module`, and standard compile-only flags.
- Encodes policy for both libstdc++ and libc++ toolchains, plus standard library module bootstrap inputs.
- Affects both compile and link invocations by inserting language selections and runtime libraries that downstream linker/tool components consume.

## Risks
- The file hardcodes ordering constraints between `libstdc++`, math libraries, libc, and ABI DSOs; incorrect ordering can break linkage only on some targets.
- Option rewriting depends on the exact decoded-option model and enum values; divergence from `c.opt` or driver option tables would cause silent misbehavior.
- Source suffix detection is intentionally heuristic; misclassification could force the wrong frontend on uncommon filenames.
- `--compile-std-module` expansion assumes specific standard library internal headers/sources exist (`bits/stdc++.h`, `bits/std.cc`, `bits/std.compat.cc`), making the path sensitive to library layout changes.

## Test/Build Signals
- Comments mention that enum values must match `stdlib_kind` in `c.opt`, which is a direct build-time consistency constraint.
- Conditional code around `HAVE_LD_STATIC_DYNAMIC` and `ENABLE_SHARED_LIBGCC` shows this file is exercised across target configurations rather than only by generic host builds.
- Behavior around experimental features, module compilation, and runtime-library ordering is likely verified by driver tests that inspect emitted link lines rather than frontend semantics.
