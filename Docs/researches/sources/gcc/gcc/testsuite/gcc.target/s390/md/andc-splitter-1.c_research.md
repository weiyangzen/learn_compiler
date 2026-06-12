# Research: sources/gcc/gcc/testsuite/gcc.target/s390/md/andc-splitter-1.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `andc-splitter-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/md`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Machine description pattern tests. Its main purpose is to lock down machine-description splitting of AND-with-complement forms into the backend's preferred instruction sequence. The concrete callable surface in this file is `andc_vv`, `andc_pv`, `andc_vp`, `andc_pp`, `main`. Scenario-shaping options include `-march=z14 -mzarch -save-temps -dP`.

## Important APIs/data structures
Defined entry points include `andc_vv`, `andc_pv`, `andc_vp`, `andc_pp`, `main`. The builtin surface is `__builtin_abort`. GCC attributes participating in semantics include `noinline`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 4 `if` condition(s), 5 `return` site(s). Named functions participating directly are `andc_vv`, `andc_pv`, `andc_vp`, `andc_pp`, `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `:18:.\* \{\\*anddi3\}`, `:18:.\* \{\\*xordi3\}`, `:24:.\* \{\\*anddi3\}`, `:24:.\* \{\\*xordi3\}`, `:30:.\* \{\\*anddi3\}`, `:30:.\* \{\\*xordi3\}`, `:36:.\* \{\\*anddi3\}`, `:36:.\* \{\\*xordi3\}`, and 2 more.

## Dependencies
DejaGNU drives it with mode `compile target lp64`, `run target lp64 && s390_useable_hw`. Compiler-option dependencies include `-march=z14 -mzarch -save-temps -dP`. Conditional skip or XFAIL filters include `"" *-*-* "-O0" ""`, `"" *-*-* "*" "-O*"`. It also depends on GCC correctly parsing attributes such as `noinline`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `:18:.\* \{\\*anddi3\}`, `:18:.\* \{\\*xordi3\}`, `:24:.\* \{\\*anddi3\}`, `:24:.\* \{\\*xordi3\}`, `:30:.\* \{\\*anddi3\}`, `:30:.\* \{\\*xordi3\}`, `:36:.\* \{\\*anddi3\}`, `:36:.\* \{\\*xordi3\}`, and 2 more, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_abort` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noinline` is part of the integration surface. The machine-description cases are effectively contracts for named backend patterns, so even small RTL splitting changes can affect them.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target lp64`, `run target lp64 && s390_useable_hw`. Compiler options: `-march=z14 -mzarch -save-temps -dP`. Final checks: `scan-assembler ":18:.\* \ \\*anddi3\ "`, `scan-assembler ":18:.\* \ \\*xordi3\ "`, `scan-assembler ":24:.\* \ \\*anddi3\ "`, `scan-assembler ":24:.\* \ \\*xordi3\ "`, `scan-assembler ":30:.\* \ \\*anddi3\ "`, `scan-assembler ":30:.\* \ \\*xordi3\ "`, `scan-assembler ":36:.\* \ \\*anddi3\ "`, `scan-assembler ":36:.\* \ \\*xordi3\ "`, and 2 more. Assembler or dump expectations mention `:18:.\* \{\\*anddi3\}`, `:18:.\* \{\\*xordi3\}`, `:24:.\* \{\\*anddi3\}`, `:24:.\* \{\\*xordi3\}`, `:30:.\* \{\\*anddi3\}`, `:30:.\* \{\\*xordi3\}`, `:36:.\* \{\\*anddi3\}`, `:36:.\* \{\\*xordi3\}`, `\tngr\?k\?\t`, `\txgr\?\t`.
