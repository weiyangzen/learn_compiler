# Research: sources/bison/src/local.mk

## Purpose
This Automake fragment defines how the Bison frontend in `src/` is built, distributed, and cleaned. Within this subset, it is the build manifest that proves which of the listed source files are compiled into `src/bison`, which are only distributed, and which generated files are expected during the build.

## Important APIs/Data Structures
The core data here is declarative make metadata: `bin_PROGRAMS = src/bison`, `src_bison_SOURCES`, `EXTRA_src_bison_SOURCES`, `BUILT_SOURCES`, `src_bison_LDADD`, `EXTRA_DIST`, and cleanup/script variables such as `CLEANDIRS`, `MOSTLYCLEANFILES`, and `nodist_bin_SCRIPTS`. The listed subset files all appear in `src_bison_SOURCES` except `i18n-strings.c`, which appears in `EXTRA_DIST`.

## Control Flow
The "control flow" is Automake evaluation. During configure/build, CPPFLAGS/LDFLAGS/CFLAGS are combined, the source list is compiled into `src/bison`, generated scanner/parser sources are created for `BUILT_SOURCES`, optional relocatable linker flags are enabled under `RELOCATABLE_VIA_LD`, and `ENABLE_YACC` gates installation of the `src/yacc` compatibility script.

## Dependencies
This file depends on Automake variables established by the broader build system, libbison linkage, gnulib/library feature variables, and generated parser/scanner artifacts. It also encodes the source-level dependency on annotation, state, relation, and scanner infrastructure outside this subset.

## Integration Points
For research purposes, this file is the authoritative build-scope map for the subset. It shows that `main.c` is linked with the grammar, automaton, output, conflict, scanner, and report modules, and that `i18n-strings.c` is intentionally not compiled. It also identifies generated files (`parse-gram.c`, scanner outputs) that surrounding code expects to exist.

## Risks
Because this is a long explicit source list, omissions or stale entries can silently skew what gets compiled or distributed. The split between `src_bison_SOURCES`, `EXTRA_src_bison_SOURCES`, `BUILT_SOURCES`, and `EXTRA_DIST` is especially important; getting `i18n-strings.c` or generated scanner/parser files into the wrong bucket would change build behavior.

## Test/Build Signals
This file is itself a build signal. Successful `make`, `make dist`, and `make distcheck` runs depend on the relationships encoded here. The comments around `src_bison_LDADD` and `ENABLE_YACC` show known sensitivity points in linkage and packaging.
