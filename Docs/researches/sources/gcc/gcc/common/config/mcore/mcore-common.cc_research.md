# Research: sources/gcc/gcc/common/config/mcore/mcore-common.cc

**Purpose**  
Supplies MCore common target defaults, mainly optimization-policy overrides and unwind selection.

**Important APIs/Data Structures**  
`mcore_option_optimization_table[]` disables function CSE, caller saves, and instruction scheduling across optimization levels and disables `-mhardlit` for size optimization. `TARGET_DEFAULT_TARGET_FLAGS`, `TARGET_OPTION_OPTIMIZATION_TABLE`, and `TARGET_EXCEPT_UNWIND_INFO` are rebound before `targetm_common` initialization.

**Control Flow**  
There are no functions; GCC consumes static tables and macros during common-target setup.

**Dependencies**  
Requires shared common-target headers and target macros like `TARGET_DEFAULT` and `sjlj_except_unwind_info`.

**Integration Points**  
The file affects generic optimization defaulting for MCore and declares SJLJ unwinding as the common exception model.

**Risks**  
This is policy-heavy and can change code quality significantly. Because the file is declarative, regressions show up only in downstream code generation or performance behavior.

**Test/Build Signals**  
Signals come from MCore option-default tests, codegen diffs under `-O*`, and successful build integration of the target hook table.
