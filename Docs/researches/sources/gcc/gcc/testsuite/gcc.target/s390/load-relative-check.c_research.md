# Research: sources/gcc/gcc/testsuite/gcc.target/s390/load-relative-check.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `load-relative-check.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Check if load-relative instructions are created. Its main purpose is to lock down relative-load relocation generation for addressable objects. The concrete callable surface in this file is `foo`, `bar`, `bar2`, `baz`. Scenario-shaping options include `-O2 -march=z10 -mzarch -fno-section-anchors`.

## Important APIs/data structures
Defined entry points include `foo`, `bar`, `bar2`, `baz`. Important local data structures include structs `s`. File-scope objects or declarations include `b`. GCC attributes participating in semantics include `packed`, `aligned`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 4 `return` site(s). Named functions participating directly are `foo`, `bar`, `bar2`, `baz`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `lgfrl\t%r.?,b.4`, `lgfrl\t%r.?,s.12`, `lgrl\t%r.?,s`, `lrl\t%r.?,b.4`, `lrl\t%r.?,s.8`, `lrl\t%r.?,s`.

## Dependencies
DejaGNU drives it with mode `compile target s390*-*-*`. Compiler-option dependencies include `-O2 -march=z10 -mzarch -fno-section-anchors`. It also depends on GCC correctly parsing attributes such as `packed`, `aligned`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `lgfrl\t%r.?,b.4`, `lgfrl\t%r.?,s.12`, `lgrl\t%r.?,s`, `lrl\t%r.?,b.4`, `lrl\t%r.?,s.8`, `lrl\t%r.?,s`, which ties the test directly to S/390 lowering details. Attribute handling through `packed`, `aligned` is part of the integration surface.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target s390*-*-*`. Compiler options: `-O2 -march=z10 -mzarch -fno-section-anchors`. Final checks: `scan-assembler "lgfrl\t%r.?,b.4" target lp64`, `scan-assembler "lgfrl\t%r.?,s.12" target lp64`, `scan-assembler "lgrl\t%r.?,s" target lp64`, `scan-assembler "lrl\t%r.?,b.4" target ! lp64`, `scan-assembler "lrl\t%r.?,s.8" target ! lp64`, `scan-assembler "lrl\t%r.?,s" target ! lp64`. Assembler or dump expectations mention `lgfrl\t%r.?,b.4`, `lgfrl\t%r.?,s.12`, `lgrl\t%r.?,s`, `lrl\t%r.?,b.4`, `lrl\t%r.?,s.8`, `lrl\t%r.?,s`.
