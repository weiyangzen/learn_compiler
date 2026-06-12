# Research: sources/gcc/gcc/common/config/sh/sh-common.cc

**Purpose**  
Implements common SuperH option normalization for architecture selection and optimization defaults.

**Important APIs/Data Structures**  
`sh_option_optimization_table[]` selects division strategy strings for size and `-O0`, and sets `simultaneous_prefetches` to 2 globally. `sh_handle_option` maps many `-m*` architecture aliases onto `MASK_ARCH` replacements such as `SELECT_SH1`, `SELECT_SH4_NOFPU`, and `SELECT_SH4A_SINGLE_ONLY`.

**Control Flow**  
The handler is a large switch over architecture-related option IDs. Each recognized option rewrites the architecture field in `x_target_flags` while preserving unrelated bits.

**Dependencies**  
Uses shared option infrastructure and SH-specific selection constants and masks from the target headers.

**Integration Points**  
This file is the common-target canonicalizer for user-selected SH architecture variants and optimization-policy defaults before deeper backend processing.

**Risks**  
The many alias cases are repetitive and easy to desynchronize from backend-supported architecture variants. Any missing or wrong `MASK_ARCH` rewrite changes ISA selection globally.

**Test/Build Signals**  
Signals are option tests for each architecture family and codegen or scheduling regressions related to division strategy and prefetch parameter defaults.
