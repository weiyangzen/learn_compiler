# Research: sources/gcc/gcc/config/aarch64/aarch64-builtin-pairs.def

**Purpose**  
Provides macro-generated pairings of related AArch64 builtins that can be folded or transformed into each other, mainly across low/high lane and widening forms.

**Important APIs/Data Structures**  
The file defines helper macros such as `LO_HI_PAIR_V_HSI`, `LO_HI_PAIR_V_US_HSI`, `LO_HI_PAIR_V_WI`, and grouped pair sets like `UNOP_LONG_LH_PAIRS`, `BINOP_LONG_LH_PAIRS`, `BINOP_WIDE_LH_PAIRS`, and `TERNOP_LONG_N_LH_PAIRS`. The includer is expected to provide `LO_HI_PAIR` and consume the expanded builtin-name pairs.

**Control Flow**  
There is no runtime control flow. The file is purely compile-time metadata generation through nested macros.

**Dependencies**  
Depends on an includer that defines `LO_HI_PAIR` and understands the naming conventions for AArch64 builtin identifiers such as `UNOP_sxtlv8hi` or `TERNOP_mlal_n`.

**Integration Points**  
Likely feeds AArch64 builtin folding, matching, or simplification tables by centralizing which builtin forms are considered fold-equivalent or structurally paired.

**Risks**  
Because the file encodes naming patterns rather than typed objects, typos or naming drift can silently break generated tables. Its correctness also depends on all paired builtins remaining semantically compatible.

**Test/Build Signals**  
Signals include successful macro expansion in includers and builtin-folding tests that exercise the generated pair relationships.
