# Research: sources/gcc/libgcc/static-object.mk

## Purpose
Generates per-source object build rules for libgcc static objects. The file is designed to be included repeatedly, each time consuming one entry from `$(iter-items)` and emitting the correct compilation rules for that source.

## Important APIs/data structures
The key variables are `iter-items`, `o`, `base`, `c_flags-$o`, and `as_flags-$o`. Important rules are `$(base)$(objext): $o` for C and assembly inputs, `$(base).vis` for generated visibility lists, and `$(base)_s$(objext)` for the secondary assembly compile used when generating `.vis` files.

## Control flow
Each inclusion pulls the first file from `$(iter-items)`, removes it from the list, computes a basename, and then branches on the file suffix. `.c` sources get a direct compile rule with a snapshotted `c_flags` value. Assembly sources go through a two-stage path: build a secondary object, generate a visibility header from it, then compile the final object with that header included. Unsupported suffixes trigger an immediate `$(error ...)`.

## Dependencies
Relies on the including makefile to define `iter-items`, `c_flags`, `gcc_compile`, `gcc_s_compile`, `gen-hide-list`, `objext`, and the usual GNU make built-ins such as `firstword`, `filter-out`, `basename`, and `notdir`.

## Integration points
This make fragment is part of libgcc’s static build orchestration rather than a standalone target. It connects the source list chosen by higher-level makefiles to the actual object rules emitted into the build graph.

## Risks
Using only `$(basename $(notdir $o))` for `base` means different sources with the same basename would collide if they are ever fed through the same inclusion context. The repeated mutation of `iter-items` also means the including makefile must control ordering carefully or the generated rule set will drift.

## Test/build signals
The explicit unsupported-suffix error is the strongest build-time signal. The assembly path’s dependence on `$(base).vis)` and `$(base)_s$(objext)` also shows that visibility-list generation is a first-class part of the static-object build process.
