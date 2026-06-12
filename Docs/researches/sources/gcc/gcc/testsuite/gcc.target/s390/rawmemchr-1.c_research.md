# Research: sources/gcc/gcc/testsuite/gcc.target/s390/rawmemchr-1.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `rawmemchr-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down string-operation lowering such as `memcpy`, `memset`, or `rawmemchr` pattern recognition. The concrete callable surface in this file is `main`. Scenario-shaping options include `-O2 -ftree-loop-distribution -fdump-tree-ldist-details -mzarch -march=z13`.

## Important APIs/data structures
Defined entry points include `main`. Macro-generated API or testcase scaffolding comes from `rawmemchrT(T, pattern)`, `rawmemchrT(int8_t, (int8_t)`, `rawmemchrT(uint8_t, 0xde)`, `rawmemchrT(int16_t, (int16_t)`, `rawmemchrT(uint16_t, 0xdead)`, `rawmemchrT(int32_t, (int32_t)`, `rawmemchrT(uint32_t, 0xdeadbeef)`, `runT(T, pattern)`, `runT(int8_t, (int8_t)`, `runT(uint8_t, 0xde)`, `runT(int16_t, (int16_t)`, `runT(uint16_t, 0xdead)`, and 2 more. Supporting local macros include `rawmemchrT`, `runT`. GCC attributes participating in semantics include `noinline`, `noclone`. Included headers contributing declarations or target intrinsics are `<string.h>`, `<assert.h>`, `<stdint.h>`, `<stdlib.h>`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Macro expansion through `rawmemchrT`, `runT` creates repeated test instances without duplicating handwritten control flow. Raw source flow markers include 1 `while` loop(s), 2 `return` site(s). Named functions participating directly are `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `generated rawmemchrQI`, `generated rawmemchrHI`, `generated rawmemchrSI`.

## Dependencies
DejaGNU drives it with mode `run`. Compiler-option dependencies include `-O2 -ftree-loop-distribution -fdump-tree-ldist-details -mzarch -march=z13`. Source-level include dependencies are `<string.h>`, `<assert.h>`, `<stdint.h>`, `<stdlib.h>`. It also depends on GCC correctly parsing attributes such as `noinline`, `noclone`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `generated rawmemchrQI`, `generated rawmemchrHI`, `generated rawmemchrSI`, which ties the test directly to S/390 lowering details. Attribute handling through `noinline`, `noclone` is part of the integration surface.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. These cases also guard target-specific expansions that are easy to perturb when generic middle-end optimization or RTL splitting changes the surrounding shape.

## Test/build signals
Mode: `run`. Compiler options: `-O2 -ftree-loop-distribution -fdump-tree-ldist-details -mzarch -march=z13`. Final checks: `scan-tree-dump-times "generated rawmemchrQI" 2 "ldist"`, `scan-tree-dump-times "generated rawmemchrHI" 2 "ldist"`, `scan-tree-dump-times "generated rawmemchrSI" 2 "ldist"`. Assembler or dump expectations mention `generated rawmemchrQI`, `generated rawmemchrHI`, `generated rawmemchrSI`.
