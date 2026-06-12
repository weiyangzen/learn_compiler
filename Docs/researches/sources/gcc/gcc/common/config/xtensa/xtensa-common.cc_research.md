# Research: sources/gcc/gcc/common/config/xtensa/xtensa-common.cc

**Purpose**  
Defines Xtensa common optimization defaults and baseline target flags for GCC's shared option layer.

**Important APIs/Data Structures**  
`xtensa_option_optimization_table[]` disables block reordering by default at all optimization levels and enables early wide-type splitting. The comments explain that assembler-driven branch relaxation makes GCC-level block reordering a poor default for Xtensa.

**Control Flow**  
No runtime functions exist. The file is purely declarative through its optimization table and default-target macro.

**Dependencies**  
Depends on shared common-target headers and optimization option identifiers.

**Integration Points**  
Changes generic optimization defaults seen by the Xtensa backend and exports them through `targetm_common`.

**Risks**  
The file encodes a backend/toolchain interaction assumption: assembler relaxation remains responsible for branch-range handling. If that changes, the `-freorder-blocks` default could become stale.

**Test/Build Signals**  
Signals are Xtensa build success and regression tests that compare code layout and wide-type splitting behavior under default optimization levels.
