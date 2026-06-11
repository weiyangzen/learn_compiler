# Research: sources/binutils-gdb/configure.ac

Source group: `group-000168-c278e6d0c953`
Grouped report: `Docs/researches/groups/group-000168-c278e6d0c953_research.md`

## `sources/binutils-gdb/configure.ac`
- Purpose: top-level Autoconf driver for the combined binutils/gdb/gcc tree. It classifies subdirectories into build/host/target buckets, decides which components are configurable for a given build-host-target triple, and emits the root `Makefile` plus propagated subconfigure arguments.
- Important symbols/configuration: `build_libs`, `build_tools`, `host_libs`, `host_tools`, `target_libraries`, `target_tools`; mutable filters `skipdirs` and `noconfigdirs`; feature knobs such as `--enable-gold`, `--enable-ld`, `--enable-lto`, `--enable-bootstrap`, `--enable-pgo-build`, `--enable-host-pie`, `--enable-host-shared`, language selection via `enable_languages`, and dependency probes for GMP/MPFR/MPC/isl.
- Dependencies: heavy use of local M4 macros from `config/*.m4`, libtool macros, shell utilities (`sed`, `awk`, `grep`, `tar`), and per-subproject helper files like `configure.tgt`, `configure.srv`, `config-lang.in`. It also tests external toolchains and math libraries.
- Integration role: central policy engine for the whole source tree. It determines which directories enter `configdirs`/`build_configdirs`/`target_configdirs`, computes tool variables like `CC_FOR_BUILD` and `CC_FOR_TARGET`, generates serialized configure dependencies, and passes ABI/toolchain-critical flags such as `FLAGS_FOR_TARGET`, `PICFLAG`, plugin options, sysroot/debug-prefix maps, and bootstrap stage flags.
- Risks: very stateful shell logic with many target-specific exclusions; order of directory lists matters for configuration serialization; quoting is delicate when re-exporting configure arguments; adding/removing a component can silently affect cross/native defaults, bootstrap legality, or target library selection.
- Study notes: follow the lifecycle `initial lists -> skip/noconfig pruning -> host/target/tool argument synthesis -> Makefile substitutions`. The language scan over `gcc/*/config-lang.in` and the GMP/MPFR/MPC detection blocks are especially important for understanding why entire frontend/runtime families appear or disappear.
