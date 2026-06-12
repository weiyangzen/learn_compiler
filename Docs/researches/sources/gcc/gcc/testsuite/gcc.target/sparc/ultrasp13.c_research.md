# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/ultrasp13.c

## Purpose
This SPARC regression test captures an UltraSPARC-specific code-generation or runtime corner case and preserves the behavior that previously regressed on that microarchitecture family.

## Important APIs/Data Structures
Functions under test: `rc_filter_sobel_3x3_horz_u8`. Compiler builtins: `__builtin_constant_p`, `__builtin_vis_faligndatav8qi`, `__builtin_vis_fexpand`, `__builtin_vis_fpack16`. Target intrinsics/macros: `_asm__()`, `_attribute__()`, `_builtin_constant_p()`, `_builtin_vis_faligndatav8qi()`, `_builtin_vis_fexpand()`, `_builtin_vis_fpack16()`, `_vector_size__()`. Notable typedefs/data layouts: `typedef unsigned char uint8_t;`, `typedef unsigned char rc_vec_t __attribute__((__vector_size__(8)));`, `typedef short rc_svec_type_ __attribute__((__vector_size__(8)));`, `typedef unsigned char rc_vec4_type_ __attribute__((__vector_size__(4)));`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Effective-target requirements: `lp64`. Key compiler options: `-O2 -mcpu=ultrasparc -mvis`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The main risk is overfitting to current backend output or target environment assumptions rather than a broader semantic guarantee.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution. Primary build flags: `-O2 -mcpu=ultrasparc -mvis`. Target gating: `lp64`.
