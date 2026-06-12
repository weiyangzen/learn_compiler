# Research: sources/gcc/gcc/m2/gm2spec.cc

## Purpose
Implements GCC driver-side argument rewriting and default library/link policy for GNU Modula-2. It decides how `.mod` inputs are classified, which gm2 libraries/plugins/scaffold options are implied, and which C++/math/pthread support libraries are added during linking.

## Important APIs/Data Structures
Key globals include library metadata arrays `library_name[]` and `library_abbrev[]`, scaffold state booleans, saved input/output decoded-option buffers, and the `Ipaths` vector of `named_path` records. Important helper functions are `append_arg`, `append_option`, `add_default_libs`, `convert_abbreviations`, `push_back_Ipath`, `push_back_lib_root`, and `add_m2_I_path`. The main entry point is `lang_specific_driver`; `lang_specific_pre_link` is a no-op stub.

## Control Flow
`lang_specific_driver` performs two passes over GCC decoded options. Pass one records dialect, source-file classification, `-flibs`, include-path groups, scaffold/plugin/static-link choices, and whether linking is still expected. Pass two rebuilds the command line, inserts `-x modula-2` around recognized Modula-2 sources when needed, replays grouped pathname/include options, injects default scaffold and module-list options, expands library abbreviations, and appends gm2, C++ runtime, math, pthread, and `shared-libgcc` link flags based on the accumulated state.

## Dependencies
Depends on GCC driver internals such as `cl_decoded_option`, `generate_option`, `fatal_error`, option indexes (`OPT_*`), and host configuration macros like `ENABLE_PLUGIN`, `ENABLE_SHARED_LIBGCC`, and `HAVE_LD_STATIC_DYNAMIC`. It also uses the C++ standard library `std::vector` and GCC allocation helpers.

## Integration Points
This file is the Modula-2 frontend's hook into GCC driver behavior and works together with [lang-specs.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/m2/lang-specs.h) to define preprocessing/compilation command lines. Its library and scaffold decisions directly affect how gm2 runtime archives, the `m2rte` plugin, and main-module generation are wired into a build.

## Risks
The file carries a lot of cross-cutting policy in one place, so option interactions are easy to regress. Library insertion order matters, especially around `libstdc++`, `libm`, and static/dynamic linker mode toggles. `gen_module_filename` is recorded but not consumed locally, which makes the state easy to misunderstand. The driver also trusts filename suffixes and grouped path bookkeeping, so custom module extensions or unusual option ordering could expose edge cases.

## Test/Build Signals
Build signals are successful frontend integration into GCC and correct option decoding. Useful validation should include compile-only, preprocess-only, and full-link driver traces; dialect defaulting; `-flibs` abbreviation expansion; scaffold option conflicts; and static vs shared library combinations.
