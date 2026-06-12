# Research: sources/autoconf/lib/autoconf/fortran.m4

## Purpose

This file is Autoconf's Fortran support layer. It defines the language backends for both `Fortran 77` and modern `Fortran`, provides compiler discovery, and emits configure-time probes for runtime libraries, symbol mangling, source-form flags, module handling, preprocessing, and a handful of compiler-specific feature flags. Its main job is to let `configure` scripts reason about Fortran toolchains with the same macro style used for C and C++.

## Important APIs and data structures

Public entry points are the `AC_PROG_F77` and `AC_PROG_FC` compiler discovery macros; the `AC_F77_LIBRARY_LDFLAGS` and `AC_FC_LIBRARY_LDFLAGS` runtime library discovery macros; the interoperability macros `AC_F77_DUMMY_MAIN`, `AC_FC_DUMMY_MAIN`, `AC_F77_MAIN`, `AC_FC_MAIN`, `AC_F77_WRAPPERS`, `AC_FC_WRAPPERS`, `AC_F77_FUNC`, and `AC_FC_FUNC`; and capability probes such as `AC_FC_SRCEXT`, `AC_FC_PP_SRCEXT`, `AC_FC_PP_DEFINE`, `AC_FC_FREEFORM`, `AC_FC_FIXEDFORM`, `AC_FC_LINE_LENGTH`, `AC_F77_IMPLICIT_NONE`, `AC_FC_IMPLICIT_NONE`, `AC_FC_MODULE_EXTENSION`, `AC_FC_MODULE_FLAG`, `AC_FC_MODULE_OUTPUT_FLAG`, `AC_F77_CRAY_POINTERS`, and `AC_FC_CRAY_POINTERS`.

Internal helpers organize most of the behavior. `AC_LANG_DEFINE` installs the `Fortran 77` and `Fortran` language descriptors, `_AC_FC` abstracts the active compiler variable (`F77` vs `FC`), `_AC_FC_DIALECT_YEAR` normalizes dialect requests, `_AC_PROG_FC` performs shared compiler search logic, `_AC_PROG_FC_V` and `_AC_PROG_FC_V_OUTPUT` extract verbose linker output, `_AC_FC_LIBRARY_LDFLAGS` parses that output into `FLIBS` or `FCLIBS`, and `__AC_FC_NAME_MANGLING` computes the cached mangling descriptor stored in `ac_cv_f77_mangling` or `ac_cv_fc_mangling`.

Important shell state includes `F77`, `FC`, `FFLAGS`, `FCFLAGS`, `FLIBS`, `FCLIBS`, `G77`, `GFC`, `FCFLAGS_<ext>`, `FC_DEFINE`, `FC_MODEXT`, `FC_MODINC`, `FC_MODOUT`, and a family of cache variables such as `ac_cv_prog_fc_v`, `ac_cv_fc_libs`, `ac_cv_fc_dummy_main`, `ac_cv_fc_main`, `ac_cv_fc_module_ext`, and `ac_cv_fc_module_flag`.

## Control flow

The file is structured in layers. It first registers the two Fortran language modes, including source extensions and default compile/link command templates. Once a configure script requests a Fortran compiler through `AC_LANG_COMPILER`, `AC_PROG_F77`, or `AC_PROG_FC`, control moves into `_AC_PROG_FC`, which searches compiler names based on dialect preference, logs version output, computes executable/object suffix behavior, tests GNU-compiler detection, and populates default debug or optimization flags through `_AC_PROG_FC_G`.

Interoperability probes then build on that compiler state. Runtime-library discovery calls `_AC_PROG_FC_V` to find the compiler's verbose-link flag, runs a link, captures the emitted linker arguments, and filters them through a large shell case analysis to keep meaningful `-L`, `-l`, archive, run-path, and linker-wrapper options while discarding noise. Dummy-main and alternate-main detection temporarily switch to C mode, link C programs against the Fortran runtime libraries, and search known entry-point spellings such as `MAIN__` and `__main`.

Name-mangling detection compiles a small Fortran object, links from C against candidate symbol spellings, and derives a three-part description: case mapping, underscore suffixing, and extra underscore behavior for names already containing underscores. That description drives both preprocessor wrapper macros and shell-variable symbol computations.

The remainder of the file is a catalogue of compiler capability probes. These loops generally save the current flags, iterate through a compiler-specific flag list, compile or link a minimal test program, cache the first successful flag, and optionally append it to `FCFLAGS` or `FFLAGS`. Module-related probes create temporary directories and module files to discover both the extension and the search/output flags.

## Dependencies

This file depends heavily on Autoconf core facilities from `general.m4` and other nearby macro libraries. It uses `AC_DEFUN`, `AC_REQUIRE`, `AC_LANG_PUSH`, `AC_LANG_POP`, `AC_CACHE_CHECK`, `AC_COMPILE_IFELSE`, `AC_LINK_IFELSE`, `AC_RUN_IFELSE`, `AC_DEFINE`, `AC_DEFINE_UNQUOTED`, `AC_SUBST`, `AC_ARG_VAR`, `AC_CHECK_TOOLS`, `AC_CANONICAL_HOST`, `AS_IF`, `AS_CASE`, and shell-function/logging helpers such as `_AC_DO_LIMIT`. It also relies on the C language backend when probing Fortran/C interoperability.

External tool dependencies are the actual Fortran compilers and basic Unix shell tools such as `sed`, `grep`, `uname`, `ls`, `mv`, and `rm`. Several probes assume they can create and remove `conftest*` artifacts and, for module checks, temporary directories.

## Integration points

This file integrates with configure scripts at the language-selection layer and at the feature-probe layer. A project that calls `AC_PROG_FC` inherits compiler variables, compile/link command templates, cache keys, and substitution variables used throughout later tests. Projects mixing Fortran with C or C++ depend on `FLIBS` or `FCLIBS`, dummy-main detection, and symbol-mangling wrappers from this file to keep cross-language linking correct.

It also feeds downstream build generation through `AC_SUBST` outputs such as `FCLIBS`, `FCFLAGS_f90`, `FC_MODEXT`, `FC_MODINC`, and `FC_MODOUT`. These values are consumed later by generated `Makefile`s or by other macros that emit compile commands for mixed-language packages.

## Risks

The code is intentionally heuristic and compiler-name driven in several places. `_AC_PROG_FC` uses ordered compiler name lists as a best-effort dialect search, so unusual vendor wrappers or renamed compilers can bypass the intended path. Verbose-link parsing is brittle by nature: `_AC_FC_LIBRARY_LDFLAGS` contains many compiler-specific output cleanups, but any change in compiler diagnostics format can silently produce incomplete or polluted `FLIBS`/`FCLIBS`.

Cross-language interoperability probes are also fragile because they depend on linker behavior, entry-point naming, and compiler-generated runtime initialization conventions. A false result in dummy-main or mangling detection can break later C/Fortran linking in ways that are hard to diagnose from the user project alone. Several feature-detection macros mutate `FCFLAGS` during probing, so incorrect save/restore logic would contaminate subsequent tests.

Cross-compilation reduces confidence for behavior that normally needs execution. Most macros here prefer compile/link-only tests, but some assumptions still depend on toolchain diagnostics rather than observable runtime behavior.

## Test and build signals

This file emits strong configure-time signals through `AC_CACHE_CHECK` messages and through generated defines and substitutions. Successful compiler discovery sets `F77`/`FC`, default flags, GNU-compiler booleans, and object/executable suffix behavior. Successful runtime-library and interoperability probes define symbols such as `F77_DUMMY_MAIN`, `FC_DUMMY_MAIN_EQ_F77`, and `FC_MAIN`, while capability probes populate cache variables like `ac_cv_fc_pp_define` and output variables like `FC_MODINC`.

Failure modes are also explicit. Many probes call `AC_MSG_ERROR` when a requested feature cannot be made to work, for example unsupported source extensions, missing preprocessing support, or the inability to determine module flags. Others only warn, such as failure to determine verbose-link options or unknown mangling schemes. From a build perspective, this file is the source of many Fortran-specific configuration branches: the generated `configure` script's output will show whether the toolchain supports free or fixed form, long lines, bounds checking, implicit-none enforcement, modules, and Cray pointers.
