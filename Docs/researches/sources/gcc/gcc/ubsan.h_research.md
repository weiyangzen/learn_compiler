# Research: sources/gcc/gcc/ubsan.h

## Purpose
This header exposes the public middle-end interface for GCC's UndefinedBehaviorSanitizer support. It gathers the enums and helper declarations that other GCC subsystems use to request or expand UBSan instrumentation.

## Important APIs/Data Structures
The header defines three enums: `ubsan_null_ckind` for the kind of null/type-mismatch check, `ubsan_print_style` for type-descriptor formatting, and `ubsan_encode_value_phase` for phase-sensitive value encoding. It declares the IFN expansion functions `ubsan_expand_bounds_ifn`, `ubsan_expand_null_ifn`, `ubsan_expand_objsize_ifn`, `ubsan_expand_ptr_ifn`, `ubsan_expand_vptr_ifn`, plus builder/helper APIs such as `ubsan_instrument_unreachable`, `ubsan_create_data`, `ubsan_type_descriptor`, `ubsan_encode_value`, `is_ubsan_builtin_p`, `ubsan_build_overflow_builtin`, `ubsan_instrument_float_cast`, `ubsan_get_source_location_type`, and `sanitize_unreachable_fn`.

## Control Flow
The header contains no executable flow, but its declarations reflect two modes of use. Some clients call builder helpers directly while constructing trees. Others route internal sanitizer functions through the expander APIs during GIMPLE lowering and sanitizer passes.

## Dependencies
The header assumes GCC tree and GIMPLE types are already visible to the includer. It does not include those heavy headers itself, which keeps it suitable as a shared declaration surface across front ends and middle-end code.

## Integration Points
This is the central contract between sanitizer-producing code and `ubsan.cc`. Front ends, gimplification helpers, and other passes can include it to ask for shared descriptor creation, runtime-call construction, or expansion of internal UBSan markers.

## Risks
Because the interface spans multiple compilation phases, misuse is easy: calling `ubsan_encode_value` with the wrong phase can force bad temporaries, and using the wrong `ubsan_null_ckind` changes runtime diagnostics. Changes to declarations here ripple into many sanitizer call sites.

## Test/Build Signals
Compilation of UBSan-enabled GCC components is the immediate build signal. Behavioral validation comes from sanitizer regression tests that indirectly exercise these declarations through their implementation in `ubsan.cc`.
