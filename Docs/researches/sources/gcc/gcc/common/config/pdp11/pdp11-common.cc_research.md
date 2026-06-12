# Research: sources/gcc/gcc/common/config/pdp11/pdp11-common.cc

**Purpose**  
Provides PDP-11 common option handling, option-struct initialization, and default target settings for assembler mode and math flags.

**Important APIs/Data Structures**  
`pdp11_handle_option` normalizes CPU/FPU/split options by clearing incompatible masks and toggles `targetm_common.have_named_sections` based on assembler dialect options. `pdp11_option_init_struct` forces finite-math-only, trapping-math, and signaling-NaNs flags off. `TARGET_DEFAULT_TARGET_FLAGS` defaults to FPU, 11/45, and Unix assembler mode.

**Control Flow**  
Decoded options enter `pdp11_handle_option`, which updates masks or the `have_named_sections` hook field. During option-struct creation, `pdp11_option_init_struct` applies floating-point behavior overrides before other passes inspect those flags.

**Dependencies**  
Uses shared GCC option machinery and PDP-11 masks like `MASK_45`, `MASK_FPU`, `MASK_AC0`, and `TARGET_UNIX_ASM_DEFAULT`.

**Integration Points**  
Touches both generic option processing and the initialized common hook object itself. The assembler-mode choices affect later section-emission behavior.

**Risks**  
Mutating `targetm_common.have_named_sections` during option handling is stateful and can be surprising if option ordering or repeated parsing changes. The explicit math-flag initialization also overrides broader compiler defaults.

**Test/Build Signals**  
Key signals are option tests for assembler dialects and CPU/FPU combinations, plus checks that math flags are disabled as intended for PDP-11 builds.
