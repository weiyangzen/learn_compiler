# Research: sources/gcc/gcc/common/config/v850/v850-common.cc

**Purpose**  
Implements NEC V850 common option handling for CPU-family selection and small-memory region sizing, plus optimization defaults and baseline target flags.

**Important APIs/Data Structures**  
`small_memory_physical_max[]` records legal upper bounds for TDA, SDA, and ZDA spaces. `v850_handle_memory_option` validates requested sizes and stores them in `x_small_memory_max`. `v850_handle_option` rewrites CPU selection masks, enables prolog/EP behavior for `-mspace`, and dispatches the memory-size options. `v850_option_optimization_table[]` enables `-mprolog-function` at `-O1+`.

**Control Flow**  
Option parsing flows through `v850_handle_option`, which either mutates target flags or delegates numeric validation to `v850_handle_memory_option`. The optimization table is then applied independently by GCC's generic option machinery.

**Dependencies**  
Uses GCC diagnostics, V850-specific CPU and memory enums, and target bit masks such as `MASK_CPU`, `MASK_V850E2`, and `MASK_PROLOG_FUNCTION`.

**Integration Points**  
This file feeds validated memory-region limits and CPU-family selection into later backend code and changes optimization defaults affecting function prolog generation.

**Risks**  
The implementation assumes numeric upper bounds alone are sufficient for memory-region validation. CPU selection uses bitmask replacement patterns that depend on mask definitions staying mutually exclusive.

**Test/Build Signals**  
Important signals are diagnostics for oversized `-mtda/-msda/-mzda` values, CPU-option parsing tests, and codegen coverage for prolog-function defaults and small-memory placement behavior.
