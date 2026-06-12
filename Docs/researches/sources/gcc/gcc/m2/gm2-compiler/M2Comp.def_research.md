# Research: sources/gcc/gcc/m2/gm2-compiler/M2Comp.def

## Purpose
This module defines the outer compilation driver loop for gm2 source files and exposes queries for the kind of module currently being compiled.

## Important APIs/Data Structures
The API consists of `compile(filename: ADDRESS)` and three boolean state queries: `CompilingDefinitionModule`, `CompilingImplementationModule`, and `CompilingProgramModule`.

## Control Flow
The driver invokes `compile` on a source filename, and other parts of the frontend can query the current module kind while that compilation is in progress. The comments imply repeated invocation across referenced source files rather than a single-file-only flow.

## Dependencies
The interface imports `SYSTEM.ADDRESS`, so filenames are passed in C-style pointer form rather than as dynamic strings.

## Integration Points
This is the orchestration seam between module scheduling and the actual frontend passes. The kind-query procedures allow downstream code to adapt behavior based on whether the active unit is a definition, implementation, or program module.

## Risks
The module exposes global compilation-mode state rather than passing mode explicitly, so reentrancy or nested compilation would be risky. Pointer-based filename input also raises the usual lifetime and encoding assumptions.

## Test/Build Signals
Useful signals are correct mode reporting during each kind of module compile and successful repeated compilation of referenced units. Build failures would show up early because many phase decisions likely branch on these boolean queries.
