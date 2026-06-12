# Research: sources/gcc/gcc/common/config/sparc/sparc-common.cc

**Purpose**  
Provides SPARC common optimization defaults and target-common registration.

**Important APIs/Data Structures**  
`sparc_option_optimization_table[]` enables redundant extension elimination (`-free`) at `-O2+`. `TARGET_DEFAULT_TARGET_FLAGS` and `targetm_common` expose SPARC default target state.

**Control Flow**  
No functions exist. GCC reads the optimization table during option-default initialization.

**Dependencies**  
Depends on core target-common headers and option IDs.

**Integration Points**  
Only affects generic optimization defaults for SPARC in the shared target layer.

**Risks**  
Low local complexity. The substantive risk is whether the `-free` default remains correct for all SPARC subtargets and assemblers.

**Test/Build Signals**  
Signals come from SPARC codegen regressions at `-O2+` and successful construction of the common hook object.
