# Research: sources/binutils-gdb/libiberty/copysign.c

Source group: `group-000522-643f70d825b0`
Grouped report: `Docs/researches/groups/group-000522-643f70d825b0_research.md`

## `sources/binutils-gdb/libiberty/copysign.c`
- **Purpose:** fallback implementation of `copysign(double,double)` for platforms lacking a libc version.
- **Important symbols:** endian-gated unions `__ieee_double_shape_type` and `__ieee_float_shape_type`; actual exported symbol is `copysign`.
- **Dependencies/configuration:** depends on compile-time endian macros `__IEEE_BIG_ENDIAN` / `__IEEE_LITTLE_ENDIAN` and optionally `__SMALL_BITFIELDS`; includes only `ansidecl.h`.
- **Integration role:** portability shim in libiberty; either flips the sign bit directly for IEEE layouts or uses a relational fallback when layout macros are unavailable.
- **Risks:** bitfield/union type-punning is ABI- and compiler-sensitive. The non-IEEE fallback is semantically weak: it does not preserve `-0.0`, may mishandle NaNs, and relies on comparisons rather than sign-bit transfer. The float-shape unions are defined here but unused in the visible function.
- **Study notes:** the real logic is tiny; most of the file is layout description for legacy targets. Treat this as “best-effort portability code,” not numerics-grade behavior.
