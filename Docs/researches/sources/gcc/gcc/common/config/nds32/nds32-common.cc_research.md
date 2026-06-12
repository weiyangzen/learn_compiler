# Research: sources/gcc/gcc/common/config/nds32/nds32-common.cc

**Purpose**  
Implements Andes NDS32 shared option validation, optimization defaults, exception-unwind policy, and default target feature bits.

**Important APIs/Data Structures**  
`nds32_handle_option` validates ISR vector size, security level, and cache block size with `error_at`. `nds32_option_optimization_table[]` controls defaults such as null-pointer-check deletion, scheduler pressure, frame-pointer omission, relax hints, alignment, and `v3push`. `nds32_except_unwind_info` selects `UI_DWARF2` for Linux ABI and `UI_SJLJ` otherwise. `TARGET_DEFAULT_TARGET_FLAGS` combines configured CPU/FPU defaults with several ISA feature masks.

**Control Flow**  
Option parsing first passes through `nds32_handle_option`, which rejects invalid numeric values. GCC then applies the optimization table by optimization level. Exception model queries go through `nds32_except_unwind_info`, which branches on `TARGET_LINUX_ABI`.

**Dependencies**  
Uses GCC diagnostic support, `exact_log2`, shared option IDs, and target-specific masks like `MASK_EXT_PERF`, `MASK_HW_ABS`, and `MASK_CMOV`.

**Integration Points**  
The file is central to NDS32 common configuration: generic option parsing, default feature selection, unwind policy, and optimization policy all enter the backend through these hooks.

**Risks**  
The option rules encode ABI-sensitive behavior, especially for Linux vs. ELF toolchains. Any divergence between these defaults and backend expectations could cause silent codegen or unwind regressions.

**Test/Build Signals**  
Important signals are diagnostics for invalid `-misr-*` and `-mcache-block-size=` values, codegen tests for default optimization flags, and ABI-sensitive exception/unwind regression tests.
