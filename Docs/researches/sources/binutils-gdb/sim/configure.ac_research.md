# Research: sources/binutils-gdb/sim/configure.ac

Source group: `group-000603-7605deff2200`
Grouped report: `Docs/researches/groups/group-000603-7605deff2200_research.md`

## `sources/binutils-gdb/sim/configure.ac`
Purpose: top-level Autoconf entry for the `sim/` subtree, selecting simulator backends, wiring toolchains, and emitting `Makefile`, `.gdbinit`, and `config.h`. Important configuration includes `--enable-sim`, `--enable-example-sims`, `--enable-targets`, `SIM_PRIMARY_TARGET`, `SIM_ENABLED_ARCHES`, and per-arch `AM_CONDITIONAL`s created by `SIM_TARGET`; the target matrix must stay aligned with `gdb/configure.tgt`. Dependencies are simulator-specific m4 macros (`SIM_AC_*`), `libiberty.m4`, `development.sh`, and per-arch `acinclude.m4` files. Integration role: it is the build-time switchboard that decides which simulator subdirs exist in the build; main risks are target-table drift, pattern-matching mistakes in triples, and arch enablement bugs that only surface in multi-target builds.
