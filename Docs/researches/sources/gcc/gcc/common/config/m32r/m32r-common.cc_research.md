# Research: sources/gcc/gcc/common/config/m32r/m32r-common.cc

**Purpose**  
Implements M32R target-common option handling, default target flags, and unwind-model selection for the GCC front end's shared option layer.

**Important APIs/Data Structures**  
`m32r_handle_option` interprets decoded command-line options and mutates `gcc_options`. It clears incompatible CPU bits for `-m32r`, nulls the cache flush helper for `-mno-flush-func`, validates `-mflush-trap=` values, and is installed via `TARGET_HANDLE_OPTION`. `TARGET_DEFAULT_TARGET_FLAGS` and `TARGET_EXCEPT_UNWIND_INFO` provide target defaults.

**Control Flow**  
GCC routes decoded options into `m32r_handle_option`, which switches on `decoded->opt_index` and either updates option state or rejects invalid trap values. After macro rebinding, `TARGETM_COMMON_INITIALIZER` captures those hooks in `targetm_common`.

**Dependencies**  
Uses shared target headers plus `opts.h` and `flags.h` for option IDs and bit masks such as `MASK_M32R2` and `MASK_M32RX`.

**Integration Points**  
Hooks into generic option decoding with `TARGET_HANDLE_OPTION`, supplies target defaults with `TARGET_DEFAULT_TARGET_FLAGS`, and forces SJLJ unwind info through `TARGET_EXCEPT_UNWIND_INFO`.

**Risks**  
The handler relies on mutually exclusive flag clearing rather than richer validation, so backend assumptions about CPU selection must stay aligned with these masks. Returning raw `value <= 15` for `-mflush-trap=` makes the valid range implicit.

**Test/Build Signals**  
No self-tests appear here. Useful signals are successful option parsing for `-m32r`, `-mno-flush-func`, and `-mflush-trap=` values and backend tests that observe SJLJ unwinding.
