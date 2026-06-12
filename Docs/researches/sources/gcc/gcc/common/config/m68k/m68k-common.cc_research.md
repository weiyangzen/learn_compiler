# Research: sources/gcc/gcc/common/config/m68k/m68k-common.cc

**Purpose**  
Provides Motorola 68k common option handling for CPU/tuning aliases and shared-library ID formatting.

**Important APIs/Data Structures**  
`m68k_handle_option` updates `gcc_options` and `opts_set` for `-m68020-40`, `-m68020-60`, and `-mshared-library-id=`. It writes both tune and CPU selectors, validates against `MAX_LIBRARY_ID`, and materializes `x_m68k_library_id_string` with `asprintf`.

**Control Flow**  
The handler switches on `decoded->opt_index`. CPU alias options force both tune and CPU state. The shared-library option emits a location-based diagnostic on overflow or computes the negative offset string used later by the backend. The hook is exported through `TARGET_HANDLE_OPTION`.

**Dependencies**  
Depends on diagnostic support for `error_at`, target enums such as `u68020_40` and `m68020`, and shared option identifiers from `opts.h`.

**Integration Points**  
This file sits between generic option decoding and later M68k backend code that consumes `x_m68k_tune_option`, `x_m68k_cpu_option`, and `x_m68k_library_id_string`.

**Risks**  
The allocated string from `asprintf` assumes GCC option-lifetime ownership is acceptable. Incorrect CPU/tune aliasing here would globally skew backend scheduling and ISA selection.

**Test/Build Signals**  
No direct tests are embedded. Good signals are diagnostics for out-of-range `-mshared-library-id=` and expected internal state when alias options are parsed.
