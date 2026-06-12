# Research: sources/gcc/gcc/testsuite/gcc.target/s390/int128load.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `int128load.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Check that int128 loads and stores are split. Its main purpose is to lock down how 128-bit constants or memory values are loaded on the 64-bit S/390 ABI. The concrete callable surface in this file is `f`. Scenario-shaping options include `-O3 -mzarch -march=zEC12`.

## Important APIs/data structures
Defined entry points include `f`. File-scope objects or declarations include `global`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `f`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `lg\t`, `stg\t`.

## Dependencies
DejaGNU drives it with mode `compile target int128`. Compiler-option dependencies include `-O3 -mzarch -march=zEC12`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `lg\t`, `stg\t`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target int128`. Compiler options: `-O3 -mzarch -march=zEC12`. Final checks: `scan-assembler-times "lg\t" 2`, `scan-assembler-times "stg\t" 2`. Assembler or dump expectations mention `lg\t`, `stg\t`.
