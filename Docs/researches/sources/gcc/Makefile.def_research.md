# Research: sources/gcc/Makefile.def

## Purpose
This AutoGen definitions file is the central declarative model for GCC's top-level build orchestration. It describes which modules exist in build/host/target phases, what recursive targets they support, which flags propagate downward, how modules depend on each other, and which language front ends participate in testing and bootstrap stages.

## Important APIs/Data Structures
The main data structures are repeated AutoGen records: `build_modules`, `host_modules`, `target_modules`, `recursive_targets`, `flags_to_pass`, `dependencies`, `lang_env_dependencies`, `languages`, and `bootstrap_stage`. Each record carries attributes such as `module`, `bootstrap`, `missing`, `no_install`, `extra_configure_flags`, `extra_make_flags`, and dependency edges through `on=` and optional `hard=true`.

## Control Flow
There is no imperative flow in the file itself; control is realized when `autogen Makefile.def` expands `Makefile.tpl` into `Makefile.in`. Conceptually, the file first declares module inventories, then common recursive targets and propagated flags, then explicit inter-module dependency edges, then language-specific test bindings, and finally bootstrap stage sequencing.

## Dependencies
It depends on AutoGen syntax and the template `Makefile.tpl`. Semantically it depends on the existence of named subprojects such as `gcc`, `binutils`, `gdb`, `libstdc++-v3`, `flex`, and many others, plus configure/make targets matching the declared module names and recursive targets.

## Integration Points
This file is one of the highest-leverage integration points in the GCC tree. It connects the top-level configure/build/install machinery across build tools, host tools, target libraries, bootstrap staging, and language-specific test invocations.

## Risks
Because it is declarative and wide in scope, small edits can alter the build graph for many platforms. Risks include dependency cycles, missing prerequisite edges, stale module metadata, incorrect propagated flags, and install-order regressions across host and target libraries.

## Test/Build Signals
Healthy behavior is seen when AutoGen regenerates a coherent top-level `Makefile.in`, recursive builds honor declared ordering, and language/bootstrap stages execute as expected. Breakage typically appears as configure-order failures, missing targets, or recursive make races.
