# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/kernels-loop-g.c

## Purpose
The file is a focused GCC testsuite case for OpenACC loop parallelization within `kernels` regions. The leading comment frames it as: Check that only one loop is analyzed, and that it can be parallelized. It relies on DejaGnu expectations more than runtime behavior.

## Important APIs/Data Structures
Notable clauses: `if`.

## Control Flow
DejaGnu annotations add 4 final dump scans.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Includes `"kernels-loop.c"`; Requests compiler options such as `--param=openacc-kernels=decompose`, `-O2`, `-g`, `-fdump-tree-parloops1-all`, `-fdump-tree-optimized`; Touches C runtime helpers `malloc`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Integrates with dump-based validation for passes/files `parloops1`, `optimized`.

## Risks
Dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping.

## Test/Build Signals
Contains `dg-skip-if`. Extra compile flags: `--param=openacc-kernels=decompose`, `-O2`, `-g`, `-fdump-tree-parloops1-all`, `-fdump-tree-optimized`. 4 final scans.
