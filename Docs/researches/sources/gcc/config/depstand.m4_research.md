# Research: sources/gcc/config/depstand.m4

## Purpose
`depstand.m4` provides standalone dependency-generation probes derived from Automake, tailored for environments where GCC requires accurate compiler dependency tracking.

## Important APIs/data structures
It defines `ZW_PROG_COMPILER_DEPENDENCIES`, `AM_SET_DEPDIR`, and `ZW_CREATE_DEPDIR`. Key variables include `depcc`, `am_compiler_list`, `am_depcomp`, `am_cv_<lang>_dependencies_compiler_type`, `DEPDIR`, and the generated `<LANG>DEPMODE`.

## Control flow
`ZW_PROG_COMPILER_DEPENDENCIES` selects a compiler command based on the requested language variable, copies `depcomp` into a temporary directory, and iterates through candidate dependency modes. For each mode it fabricates a multi-include source file, invokes `depcomp`, checks that dependency output names both headers and objects correctly, and filters out misleading ICC-style warnings about unsupported options. Failure to find a usable mode is fatal. `AM_SET_DEPDIR` chooses the dependency directory name, and `ZW_CREATE_DEPDIR` arranges for that directory to be created by `config.status`.

## Dependencies
It depends on Autoconf, GNU make, the `depcomp` helper in `$ac_aux_dir`, and working compiler invocations for the probed language.

## Integration points
Expanded configure scripts use the detected depmode and depdir in generated makefiles so dependency files are created reliably during builds.

## Risks
Dependency generation is compiler-specific and easy to mis-detect. The macro intentionally errors on failure because bad dependency tracking can cause incorrect builds, but that also means more configure-time brittleness.

## Test/build signals
Signals include configure cache entries for dependency style, creation of `DEPDIR`, and later make runs producing and consuming `.Po` files without stale-header rebuild bugs.
