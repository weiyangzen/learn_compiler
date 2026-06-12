# Research: sources/gcc/gcc/testsuite/gcc.target/s390/larl-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `larl-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Check if load-address-relative instructions are created. Its main purpose is to lock down whether literal or symbol addresses use the expected `larl`-based relative-address sequence. The concrete callable surface in this file is `foo1`, `foo2`, `foo3`, `foo4`. Scenario-shaping options include `-O2 -march=z10 -mzarch -fno-section-anchors`.

## Important APIs/data structures
Defined entry points include `foo1`, `foo2`, `foo3`, `foo4`. File-scope objects or declarations include `align_default`. GCC attributes participating in semantics include `packed`, `aligned`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 4 `return` site(s). Named functions participating directly are `foo1`, `foo2`, `foo3`, `foo4`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `lgrl\t%r2,`, `lrl\t%r2,`, `larl\t%r2,align2`, `larl\t%r2,align4`, `larl\t%r2,align_default`.

## Dependencies
DejaGNU drives it with mode `compile target s390*-*-*`. Compiler-option dependencies include `-O2 -march=z10 -mzarch -fno-section-anchors`. It also depends on GCC correctly parsing attributes such as `packed`, `aligned`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `lgrl\t%r2,`, `lrl\t%r2,`, `larl\t%r2,align2`, `larl\t%r2,align4`, `larl\t%r2,align_default`, which ties the test directly to S/390 lowering details. Attribute handling through `packed`, `aligned` is part of the integration surface.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target s390*-*-*`. Compiler options: `-O2 -march=z10 -mzarch -fno-section-anchors`. Final checks: `scan-assembler "lgrl\t%r2," target lp64`, `scan-assembler "lrl\t%r2," target ! lp64`, `scan-assembler "larl\t%r2,align2"`, `scan-assembler "larl\t%r2,align4"`, `scan-assembler "larl\t%r2,align_default"`. Assembler or dump expectations mention `lgrl\t%r2,`, `lrl\t%r2,`, `larl\t%r2,align2`, `larl\t%r2,align4`, `larl\t%r2,align_default`.
