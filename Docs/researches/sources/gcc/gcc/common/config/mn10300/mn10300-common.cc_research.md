# Research: sources/gcc/gcc/common/config/mn10300/mn10300-common.cc

**Purpose**  
Defines MN10300 common optimization defaults, option normalization for processor selection, and the common unwind/default-flag policy.

**Important APIs/Data Structures**  
`mn10300_option_optimization_table[]` selects `REORDER_BLOCKS_ALGORITHM_STC` at `-O2+`. `mn10300_handle_option` maps `-mam33`, `-mam33-2`, and `-mam34` to `x_mn10300_processor` enum values. The file also installs SJLJ unwinding and a compound `TARGET_DEFAULT_TARGET_FLAGS` mask.

**Control Flow**  
Option parsing enters `mn10300_handle_option`, which derives processor state from boolean option values. The rest of the file is declarative hook setup through preprocessor rebinding.

**Dependencies**  
Uses GCC option infrastructure and MN10300-specific processor enums and target masks such as `MASK_MULT_BUG` and `MASK_ALLOW_LIW`.

**Integration Points**  
Feeds processor choice into later MN10300 backend logic and changes global optimization defaults through `TARGET_OPTION_OPTIMIZATION_TABLE`.

**Risks**  
The handler encodes fallback behavior with `MIN(PROCESSOR_AM33, PROCESSOR_DEFAULT)`, so backend enum ordering matters. Optimization-default changes here directly affect block layout and code size.

**Test/Build Signals**  
Signals include option tests for processor aliases, assembly/codegen checks for processor-specific behavior, and optimization regressions that depend on the STC reorder setting.
