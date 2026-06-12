# Research: sources/gcc/gcc/common/config/pa/pa-common.cc

**Purpose**  
Implements HPPA shared option normalization for architecture-version aliases and default target flags.

**Important APIs/Data Structures**  
`pa_handle_option` rewrites `x_target_flags` for several synonym groups: PA-RISC 1.0 clears both `MASK_PA_11` and `MASK_PA_20`, 1.1 sets `MASK_PA_11` and clears `MASK_PA_20`, and 2.0 enables both. `TARGET_DEFAULT_TARGET_FLAGS` merges configured defaults and CPU defaults.

**Control Flow**  
The handler uses a `switch` on `decoded->opt_index` and mutates architecture bits in place. The resulting hook is exported via `TARGET_HANDLE_OPTION`.

**Dependencies**  
Uses shared option IDs and PA-specific target masks from the target headers.

**Integration Points**  
Acts as the architecture-alias normalization layer before later HPPA backend code interprets target flags.

**Risks**  
The behavior depends on mask semantics staying stable. If backend code adds more architecture-state dimensions, simple flag twiddling here may stop being sufficient.

**Test/Build Signals**  
Useful signals are option parsing tests for the alias spellings and codegen differences for PA-RISC 1.0, 1.1, and 2.0 selections.
