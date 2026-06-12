# Research: sources/automake/m4/depend.m4

## Purpose
`depend.m4` is Automake's configure-time dependency-tracking engine. It probes compiler dependency styles, chooses the right `depcomp` mode, and publishes the substitutions and conditionals needed for generated makefiles to include `.Po`/`.Plo` fragments.

## Important APIs/Data Structures
- Macros: `_AM_DEPENDENCIES(NAME)`, `AM_SET_DEPDIR`, and `AM_DEP_TRACK`.
- Cache variables like `am_cv_CC_dependencies_compiler_type` hold the selected compiler mode.
- Substitutions include `DEPDIR`, `AMDEPBACKSLASH`, `am__nodep`, and per-language `NAMEDEPMODE`.
- Conditionals include `AMDEP` and `am__fastdepNAME`.

## Control Flow
- `AM_DEP_TRACK` parses `--enable/--disable-dependency-tracking` and, when enabled, points `am_depcomp` at `$ac_aux_dir/depcomp`.
- `_AM_DEPENDENCIES` builds a scratch directory, copies `depcomp`, synthesizes test sources and headers, then iterates through candidate `depmode` values until one both emits correct dependencies and survives a `make` include test.
- Special branches handle universal binaries, modes that do not support `-c -o`, and non-side-effect modes.
- `AM_SET_DEPDIR` derives the dependency directory name from `am__leading_dot`, letting DOS-like filesystems fall back from `.deps` to `_deps`.

## Dependencies
- Requires `AM_SET_DEPDIR`, `AM_OUTPUT_DEPENDENCY_COMMANDS`, `AM_MAKE_INCLUDE`, `AM_DEP_TRACK`, and `AM_SET_LEADING_DOT`.
- Uses the distributed `depcomp` helper plus external shell tools `cp`, `mkdir`, `rm`, `grep`, `sed`, and `${MAKE-make}`.
- Tied closely to compiler and make behavior.

## Integration Points
- `AM_INIT_AUTOMAKE` in `m4/init.m4` wires this macro into `AC_PROG_CC`, `AC_PROG_CXX`, `AC_PROG_OBJC`, and `AC_PROG_OBJCXX`, and language-specific macros such as `AM_PROG_AS`, `AM_PROG_GCJ`, and `AM_PROG_UPC` also call it.
- `m4/depout.m4` consumes the chosen mode to bootstrap dependency fragments after configure.
- Generated makefiles use the substitutions and conditionals emitted here to include or skip dependency tracking logic.

## Risks
- This file encodes many compiler quirks; even minor changes can break obscure vendor compilers or non-GNU make variants.
- The configure-time probes create and inspect real build artifacts, so filesystem or sandbox restrictions can cause false negatives.
- Dependency tracking can be disabled as an escape hatch, which is useful but can mask regressions if overused.

## Test/Build Signals
- Strong signals include configure log entries for "dependency style of $depcc" and successful bootstrapping of `.Po`/`.Plo` files.
- `am__fastdepNAME` becomes true only for specific fast GCC3-style modes, affecting generated rule selection.
- Failure messages point users toward `MAKE=gmake` or `--disable-dependency-tracking`, which reflects the expected recovery path.
