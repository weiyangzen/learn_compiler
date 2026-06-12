# Research: sources/gcc/gcc/cppbuiltin.cc

## Purpose
`cppbuiltin.cc` defines language-independent preprocessor builtins shared by GCC front ends that drive `cpplib`. It turns compiler configuration, target properties, and active optimization/sanitizer flags into predefined macros such as `__GNUC__`, `__OPTIMIZE__`, endianness markers, atomic memory-model constants, and basic type size macros.

## Important APIs/data structures
- `parse_basever(int *, int *, int *)`: lazily parses `BASEVER` into cached major/minor/patch components.
- `define_language_independent_builtin_macros(cpp_reader *)`: public entry point that sequences all builtin-macro emission.
- Internal helpers:
  - `define__GNUC__`
  - `define_builtin_macros_for_compilation_flags`
  - `define_builtin_macros_for_lp64`
  - `define_builtin_macros_for_type_sizes`
- Core external API usage is through `cpp_define` and `cpp_define_formatted` on `cpp_reader *pfile`.
- Data comes from global backend/front-end nodes and flags such as `integer_type_node`, `size_type_node`, `targetm.float_words_big_endian()`, `flag_pic`, `flag_sanitize`, and `global_options`.

## Control flow
`define_language_independent_builtin_macros` is the only exported workflow and runs in a fixed order:
1. `define__GNUC__` emits version and atomic memory-order constants.
2. `define_builtin_macros_for_compilation_flags` emits macros gated by PIC/PIE, sanitizer, optimization, and math-mode flags.
3. `define_builtin_macros_for_lp64` emits `_LP64`/`__LP64__` only when the target matches the expected ILP32/LP64 precision pattern.
4. `define_builtin_macros_for_type_sizes` emits `__SIZEOF_*__`, byte order, float word order, `__CHAR_BIT__`, and pointer-size macros.

The file mostly performs pure configuration-to-macro translation, with the main notable branch points being conditional macro emission and special handling for PDP endianness.

## Dependencies
- Local includes: [sources/gcc/gcc/cppbuiltin.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cppbuiltin.h:1)
- GCC subsystems:
  - `cpplib.h` for macro-definition APIs.
  - `version.h` for `BASEVER` and `version_string`.
  - `flags.h` and `memmodel.h` for optimization/sanitizer and memory-model enums.
  - `target.h` and `tree.h` for target hooks and canonical type nodes.

## Integration points
- Called by front ends that initialize a `cpp_reader` and want the standard GCC predefined macro set.
- Couples target/backend state with preprocessing behavior, so mismatches here change visible preprocessing contracts for all users of `-dM`, conditional compilation, and libc headers that rely on builtin macros.
- Shares the public declarations in [sources/gcc/gcc/cppbuiltin.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cppbuiltin.h:1).

## Risks
- Pointer size is derived from `POINTER_SIZE` without using `ptr_type_node`, explicitly because `backend_init` may not have run under `-E`; any change to initialization ordering could break this assumption.
- `parse_basever` trusts `BASEVER` formatting and falls back from `major.minor.patchlevel` to `major.minor`; unusual version strings would silently coerce patchlevel to zero.
- Macro values are wired directly to global option flags, so option semantics drift elsewhere can produce preprocessing ABI changes here.
- LP64 detection is intentionally pattern-based; unusual ABIs with 64-bit longs and pointers but non-32-bit ints would not advertise `_LP64`.

## Test/build signals
- Build signal: this file must compile anywhere the common preprocessor stack is available, so include dependencies are minimal and stable.
- Behavioral signals are usually observed through preprocessing output, especially `-dM -E`, target header behavior, and tests that check predefined macros under combinations of `-fPIC`, `-fPIE`, sanitizer flags, optimization flags, and endianness-sensitive targets.
- There are no self-contained tests in the file; regressions surface as front-end macro mismatches rather than linker/runtime failures.
