# Research: sources/gcc/gcc/common/config/vax/vax-common.cc

**Purpose**  
Defines the minimal VAX target-common object and baseline target flags.

**Important APIs/Data Structures**  
The file only sets `TARGET_DEFAULT_TARGET_FLAGS` to `TARGET_DEFAULT` and instantiates `targetm_common`.

**Control Flow**  
There is no runtime logic. All behavior is declarative through macro rebinding and `TARGETM_COMMON_INITIALIZER`.

**Dependencies**  
Depends on core GCC target-common headers and VAX target macro definitions.

**Integration Points**  
Acts as the common target registration point for VAX option defaults.

**Risks**  
Extremely small local surface. The only meaningful risk is stale default-target configuration.

**Test/Build Signals**  
Signals are successful VAX target builds and correct default option-state initialization.
