# Research: sources/bison/examples/c/reccalc/local.mk

## Purpose
This Automake fragment integrates the `reccalc` example and contains the most elaborate generated-file coordination in the C examples. Its purpose is to safely manage multiple outputs from Flex and cross-dependencies between generated parser and scanner headers during parallel builds.

## Important APIs/Data Structures
The main structures are the `if FLEX_WORKS` gate, `check_PROGRAMS`, `TESTS`, `nodist_%C%_reccalc_SOURCES`, `BUILT_SOURCES`, the object-ordering shims for `parse.o` and `scan.o`, the multi-output `scan.c scan.h: scan.stamp` rule with lock-directory coordination, and cleanup/distribution variables.

## Control Flow
Under `FLEX_WORKS`, the fragment registers the program and test and treats the generated scanner files as built sources. The custom `scan.stamp` logic serializes concurrent scanner generation: one process acquires a directory lock and creates the outputs, while followers wait for the stamp to appear and then continue.

## Dependencies
It depends on Flex support, Automake's object naming conventions, `$(MKDIR_P)`, shell portability for trap/lock logic, and the parser regeneration dependency `%D%/parse.c: $(dependencies)`. The comments explicitly target Automake's limitations around multiple outputs.

## Integration Points
This file integrates with `reccalc/parse.y`, `reccalc/scan.l`, `reccalc.test`, and the parent C examples aggregator. It is also a build-system companion to the parser/scanner mutual inclusion relationship in the example sources.

## Risks
The stamp-and-lock logic is the main risk surface: if object names, paths, or lock cleanup behavior drift, parallel builds can hang or produce partial outputs. Flex version differences around `--header` versus `--header-file` are another compatibility concern, though the comments account for that explicitly.

## Test/Build Signals
Signals include conditional `%D%/reccalc`, `%D%/reccalc.test`, `BUILT_SOURCES` for generated scanner files, creation of `%D%/scan.stamp`, and cleanup of `scan.[ch]`, `parse.[ch]`, `.output`, and stamp files.
