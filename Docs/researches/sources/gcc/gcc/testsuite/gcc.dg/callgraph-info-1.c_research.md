# Research: sources/gcc/gcc/testsuite/gcc.dg/callgraph-info-1.c

## Purpose
Validates `-fcallgraph-info` output for a simple alias pair so the callgraph dump still records the alias edge in the generated `.ci` graph.

## Important APIs/Data Structures
Defined functions: `f`. The key API is GCC's `__attribute__((__alias__("f")))`, paired with the `.ci` dump that `scan-dump-times` inspects after compilation.

## Control Flow
Compilation defines `f` and an alias `g`, then the DejaGnu final scan inspects the generated callgraph-info dump after code generation. There is no runtime path.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "-fcallgraph-info", dg-require-effective-target alias, dg-final { scan-dump-times "ci" "triangle" 1 "ci" {{`. Requires the `alias` effective target because the test hinges on ELF-style alias support.

## Integration Points
Hooks into the driver option `-fcallgraph-info`, alias lowering, and dump-file generation. The test integrates with DejaGnu's `scan-dump-times` stage rather than any executable.

## Risks
Dump-format drift is the main hazard. The alias behavior can stay correct while the `.ci` textual marker changes and breaks the scan.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-fcallgraph-info"`. Relies on post-build dump or assembler scans.
