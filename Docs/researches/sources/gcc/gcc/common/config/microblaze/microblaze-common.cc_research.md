# Research: sources/gcc/gcc/common/config/microblaze/microblaze-common.cc

**Purpose**  
Defines the MicroBlaze target-common object and sets default target flags for shared option processing.

**Important APIs/Data Structures**  
The only substantive hook customization is `TARGET_DEFAULT_TARGET_FLAGS = TARGET_DEFAULT`. `targetm_common` is emitted with `TARGETM_COMMON_INITIALIZER`.

**Control Flow**  
No runtime logic exists. GCC reads the default-flag macro through the initialized common hook structure.

**Dependencies**  
Depends only on the core GCC target-common headers and target macro definitions from `tm.h`.

**Integration Points**  
Acts as the common-target bridge for MicroBlaze so generic code can obtain default option bits.

**Risks**  
Very low local complexity. The main risk is drift between this default flag definition and backend expectations.

**Test/Build Signals**  
No local diagnostics or tests. Successful MicroBlaze target build and correct default option behavior are the practical signals.
