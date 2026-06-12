# Research: sources/gcc/gcc/common/config/mips/mips-common.cc

**Purpose**  
Implements shared MIPS option handling for cache-flush behavior, floating-point mode exclusivity, and baseline target flags.

**Important APIs/Data Structures**  
`mips_handle_option` clears `x_mips_cache_flush_func` for `-mno-flush-func`, clears `MASK_FLOATXX` for explicit `-mfp32/-mfp64`, and clears `MASK_FLOAT64` for `-mfpxx`. `TARGET_DEFAULT_TARGET_FLAGS` combines configured defaults, CPU/endian defaults, and zero-divide checking.

**Control Flow**  
Decoded options are dispatched through a small `switch`. The handler normalizes mutually exclusive floating-point mode bits before the backend sees them.

**Dependencies**  
Uses option IDs and target bit masks from the shared GCC option system plus MIPS-specific masks in `tm.h`.

**Integration Points**  
The file plugs into generic option parsing with `TARGET_HANDLE_OPTION` and establishes baseline target state through `TARGET_DEFAULT_TARGET_FLAGS`.

**Risks**  
Incorrect mask clearing here would create contradictory FP configurations that later code may not defend against. The file assumes these normalizations are sufficient without extra diagnostics.

**Test/Build Signals**  
Expected signals are option-parser tests for `-mfp*` combinations and codegen tests that rely on the resulting FP ABI/mode state.
