# Research: sources/gcc/gcc/common/config/s390/s390-common.cc

**Purpose**  
Provides IBM S/390 common target policy: processor capability tables, optimization defaults, option initialization, option validation, and split-stack support checks.

**Important APIs/Data Structures**  
`processor_flags_table[]` maps z-architecture generations to accumulated processor feature masks. `s390_option_optimization_table[]` enables scheduler pressure, loop-unroll defaults, disables caller-saves, and enables `-mmvcle` for size builds. `s390_option_init_struct` forces asynchronous unwind tables and section anchors on by default. `s390_handle_option` validates power-of-two stack guard and stack size values. `s390_supports_split_stack` gates `-fsplit-stack` to GNU/Linux builds.

**Control Flow**  
At initialization, default flags are written into the option struct. During option parsing, specific numeric options are validated with `exact_log2`. Later, split-stack support queries branch on `OPTION_GLIBC_P(opts)` when available and optionally emit a diagnostic.

**Dependencies**  
Depends on S/390 processor feature macros, shared GCC diagnostics, option IDs, and possibly `OPTION_GLIBC_P` from configuration-specific headers.

**Integration Points**  
The processor flag table is backend-consumed capability metadata. The rest of the file integrates with generic option setup, split-stack capability queries, and optimization defaulting.

**Risks**  
The processor table must stay in sync with enum ordering elsewhere. The split-stack gate is intentionally conservative, so libc or ABI changes require coordinated updates.

**Test/Build Signals**  
Strong signals are option diagnostics for invalid stack sizes, codegen tests for optimization defaults, and target capability tests keyed to specific z-architecture generations and split-stack support.
