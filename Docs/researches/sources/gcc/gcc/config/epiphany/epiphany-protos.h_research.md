# Research: sources/gcc/gcc/config/epiphany/epiphany-protos.h

## Purpose
Centralizes function declarations for the Epiphany backend, especially helpers referenced from machine descriptions, generated code, and auxiliary passes.

## Important APIs/Data Structures
- Condition and compare APIs: `epiphany_select_cc_mode`, `gen_compare_reg`.
- Prologue/epilogue and frame APIs: `epiphany_expand_prologue`, `epiphany_expand_epilogue`, `epiphany_initial_elimination_offset`.
- Mode-switching APIs: `emit_set_fp_mode`, `epiphany_mode_needed`, `epiphany_mode_after`, `epiphany_insert_mode_switch_use`, `epiphany_expand_set_fp_mode`.
- Target helpers: `epiphany_is_long_call_p`, `epiphany_small16`, `epiphany_regno_rename_ok`, `epiphany_start_function`, alignment hooks, interrupt predicates.
- Declares `get_attr_sched_use_fpu` explicitly to work around generated-header inclusion issues.

## Control Flow
The file itself is declarative. Control passes through these declarations from:
1. `.md` patterns and generated code into `epiphany.cc`.
2. Mode-switching passes into backend hook implementations.
3. Final emission and ABI logic through prologue/epilogue and start-function helpers.

## Dependencies
- Gated declarations depend on `RTX_CODE` and `HARD_CONST`.
- Shares signatures with generated files like `insn-attr.h`.
- Requires `epiphany.cc` to remain the authoritative implementation source.

## Integration Points
- Included by backend code and machine-description-generated C/C++.
- Acts as the contract surface between target hooks, peepholes, and custom RTL passes.
- The workaround declaration for `get_attr_sched_use_fpu` protects build ordering around generated files.

## Risks
- Prototype drift would surface as build breaks or, worse, subtly mismatched calling conventions in C++ compilation units.
- Conditional declarations must mirror the surrounding GCC build environment precisely.

## Test/Build Signals
- Primary signal is successful backend compilation, especially generated files that include the header indirectly.
- Regressions are likely to appear during target build, RTL generation, or `gencondmd`/attribute-related compilation.
