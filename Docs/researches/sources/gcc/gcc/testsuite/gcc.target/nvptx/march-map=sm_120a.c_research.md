# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/march-map=sm_120a.c

## Purpose
This NVPTX testsuite file targets option-to-macro mapping and PTX target selection. There is no runtime body; success depends on the selected target macros and option mapping.

## Important APIs/Data Structures
File-scope state under observation: `int dummy`.

## Control Flow
There is no executable control flow. Preprocessor checks either accept the selected target macros or deliberately fail the compile.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options {-march-map=sm_120a -mptx=_} }`, `{ dg-additional-options -save-temps }`.

## Integration Points
The file plugs directly into the NVPTX backend path for option-to-macro mapping and PTX target selection.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do assemble }. Options: { dg-options {-march-map=sm_120a -mptx=_} }; { dg-additional-options -save-temps }. Final checks: `{ dg-final { scan-assembler-times {(?n)^ \.version 7\.8$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^ \.target sm_89$} 1 } }`.
