# Research: sources/ccache/src/ccache/argprocessing.cpp

## Purpose
This file implements ccache’s core compiler-command parser. It decides whether a command is cacheable, classifies arguments into preprocessor/compiler/hash buckets, derives output and side-output paths, and populates `ArgsInfo` with the semantic facts later stages need.

## Important APIs/Data Structures
- Public entrypoint: `process_args(Context& ctx) -> tl::expected<ProcessArgsResult, core::Statistic>`.
- Public helpers:
  - `is_precompiled_header(path)`
  - `option_should_be_ignored(arg, patterns)`
- Internal state carrier: `ArgumentProcessingState`, which tracks:
  - compile-vs-link markers (`found_c_opt`, `found_dc_opt`, `found_S_opt`, `found_syntax_only`, `found_analyze_opt`)
  - precompiled-header state (`found_pch`, `found_Yu`, `found_Yc`, `found_Fp_file`, `found_valid_Fp`, `found_fpch_preprocess`)
  - dependency-generation state (`found_mf_opt`, `found_wp_md_or_mmd_opt`, `found_md_or_mmd_opt`, `output_dep_origin`)
  - language, color, and architecture details (`explicit_language`, `color_diagnostics`, `xarch_args`)
  - argument partitions accumulated through `add_common_arg`, `add_compiler_only_arg`, `add_compiler_only_arg_no_hash`, `add_extra_args_to_hash`, and `add_native_arg`
- Internal helper routines:
  - `detect_pch(...)`
  - `process_profiling_option(...)`
  - `make_dash_option(...)`
  - `is_msvc_z_debug_option(...)`
  - `process_option_arg(...)`
  - `process_arg(...)`
  - default extension helpers for object and PCH outputs

## Control Flow
`process_args` starts by copying `ctx.orig_args` into a mutable temporary argument list so response files and CUDA option files can be expanded in place. It resets `ArgsInfo` and `ArgumentProcessingState`, seeds the compiler executable into both argument streams, and then walks arguments one by one through `process_arg`.

`process_arg` delegates to `process_option_arg` first. That lower-level parser handles most recognized options, returning either:
- `Statistic::none` for a successfully handled argument,
- a specific nonzero `Statistic` for an unsupported or malformed case,
- or `nullopt` when the token was not recognized as an option and should be reconsidered as a potential input file.

During this pass the file performs several major transformations and decisions:
- expands response files (`@file`) and CUDA `--options-file` contents;
- normalizes MSVC slash options into dash-prefixed form for easier matching;
- classifies arguments into preprocessor-visible arguments versus compiler-only or hash-only arguments;
- detects unsupported or cache-hostile options and disables direct mode or bails out with a precise statistic;
- derives language, output object path, dependency file path, profile paths, split-dwarf path, stack-usage/callgraph side outputs, diagnostic output paths, and MSVC source-dependency outputs;
- records whether the full command line or the actual current working directory must become part of the hash;
- interprets PCH usage and generation across GCC/Clang/MSVC styles, including `/Yu`, `/Yc`, `/Fp`, `-include-pch`, `-include-pth`, and extension-based heuristics;
- tracks architecture-specific `-arch` and `-Xarch_*` argument groupings;
- recognizes and special-cases modules, sanitizer ignorelists, sysroots, debug-prefix maps, coverage-prefix maps, dependency-target flags, and diagnostic-color options.

After the main scan, `process_args` performs a second phase of semantic validation and normalization. It rejects missing input files, link invocations, unsupported combinations like `-Wp,-M[M]D` with `-MF`, unsupported MSVC debug formats, invalid output paths, and language or PCH combinations that require sloppiness settings not enabled in the config. It then rewrites some paths to be relative for better cache hits, computes default output filenames when not explicitly supplied, finalizes dependency targets, installs automatic `/showIncludes` behavior for MSVC depend mode, re-adds required compiler-only `-c`/`/c` flags, and returns the partitioned `ProcessArgsResult`.

## Dependencies
- Project types and helpers:
  - `Context`, `Config`, `ArgsInfo`
  - `compopt.*` option classification helpers
  - `language.*` language detection helpers
  - `core/common.hpp` for relative-path rewriting
  - `depfile.hpp` for escaped dependency targets
  - `util::Args`, `DirEntry`, filesystem/path/string/tokenizer/logging utilities
- Platform behavior:
  - `unistd.h` and `isatty` for color-output heuristics on supported systems
  - filesystem existence/type checks throughout
- Metrics/error model:
  - extensive use of `core::Statistic` values as structured reasons caching cannot proceed

## Integration Points
- This is one of the main decision points before ccache performs hashing, preprocessing, or cache lookup.
- It populates `ctx.args_info`, which later compilation and storage logic consume.
- It relies heavily on `compopt.cpp`’s option taxonomy; adding new compiler options generally requires coordinated changes there and here.
- CMake/build scripts in this work item matter indirectly because compiler families and optional backends selected there influence which branches in this parser are exercised, especially for MSVC, Clang, GCC, NVCC, Redis, and HTTP-related builds.

## Risks
- The parser encodes many compiler-specific quirks, so subtle upstream flag-behavior changes can cause silent cache misses or incorrect cacheability decisions.
- Several safety decisions intentionally reject “too hard” combinations. That protects correctness but means feature coverage grows only when new cases are modeled explicitly.
- Some behavior is config-sensitive in non-obvious ways, especially direct mode, depend mode, sloppiness flags, base-dir rewriting, and PCH support.
- The file is large and stateful; regressions can appear when adding one option family because the same token may affect hashing, compiler invocation, and output-file inference simultaneously.

## Test/Build Signals
- Build-time signals are indirect: the file compiles into `ccache_framework` via `src/ccache/CMakeLists.txt`.
- Runtime validation comes from integration tests and CI runs that exercise many compiler command-line shapes across platforms.
- The returned `core::Statistic` values and logging calls are also operational signals, since they explain why caching was disabled for a given invocation.
