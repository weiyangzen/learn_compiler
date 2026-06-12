# Research: sources/gcc/gcc/testsuite/gcc.target/s390/htm-builtins-compile-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `htm-builtins-compile-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as This checks the availability of the low-level builtins introduced for transactional execution. Its main purpose is to lock down the S/390 hardware transactional memory builtins, constants, and restart/abort corner cases. The concrete callable surface in this file is `foo`, `__builtin_tbegin`, `tabort1`, `tabort2`, `tabort3`, `tabort4`, `tabort5`, `tabort6`, `tabort7`, `tabort8`. Scenario-shaping options include `-O3 -march=zEC12 -mzarch`.

## Important APIs/data structures
Defined entry points include `foo`, `__builtin_tbegin`, `tabort1`, `tabort2`, `tabort3`, `tabort4`, `tabort5`, `tabort6`, `tabort7`, `tabort8`. File-scope objects or declarations include `global`, `g`, `global_tdb`. The builtin surface is `__builtin_tbegin`, `__builtin_tbegin_nofloat`, `__builtin_tbegin_retry`, `__builtin_tbegin_retry_nofloat`, `__builtin_tbeginc`, `__builtin_tx_nesting_depth`, `__builtin_non_tx_store`, `__builtin_tend`, `__builtin_tx_assist`, `__builtin_tabort`. Included headers contributing declarations or target intrinsics are `<stdint.h>`, `<htmintrin.h>`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 1 `while` loop(s). Named functions participating directly are `foo`, `__builtin_tbegin`, `tabort1`, `tabort2`, `tabort3`, `tabort4`, `tabort5`, `tabort6`, `tabort7`, `tabort8`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `tabort\t255`, `tbegin\t0,`, `tbegin\t`, `tbeginc\t`, `tabort\t`, `ppa\t`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3 -march=zEC12 -mzarch`. Source-level include dependencies are `<stdint.h>`, `<htmintrin.h>`. The HTM cases also depend on `htmintrin.h` and on a target configuration whose `-march` level exposes the transactional-execution builtins being tested.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `tabort\t255`, `tbegin\t0,`, `tbegin\t`, `tbeginc\t`, `tabort\t`, `ppa\t`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_tbegin`, `__builtin_tbegin_nofloat`, `__builtin_tbegin_retry`, `__builtin_tbegin_retry_nofloat`, `__builtin_tbeginc`, `__builtin_tx_nesting_depth`, `__builtin_non_tx_store`, `__builtin_tend`, `__builtin_tx_assist`, `__builtin_tabort` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `compile`. Compiler options: `-O3 -march=zEC12 -mzarch`. Final checks: `scan-assembler-times "tabort\t255" 1`, `scan-assembler-times "tbegin\t0," 17`, `scan-assembler-times "tbegin\t" 41`, `scan-assembler-times "tbeginc\t" 1`, `scan-assembler-times "tabort\t" 8`, `scan-assembler "ppa\t"`. Assembler or dump expectations mention `tabort\t255`, `tbegin\t0,`, `tbegin\t`, `tbeginc\t`, `tabort\t`, `ppa\t`.
