# Research: sources/gcc/gcc/common/common-targhooks.h

## Purpose
This header publishes the default common-target hook functions and data objects implemented in `common-targhooks.cc`.

## Important APIs/Data Structures
It declares `default_except_unwind_info`, `dwarf2_except_unwind_info`, `sjlj_except_unwind_info`, `default_target_handle_option`, `default_get_valid_option_values`, `empty_optimization_table`, and `default_compute_multilib`.

## Control Flow
There is no local runtime flow. The header is purely declarative and exists so the macro-expanded hook initializers can reference the default hook implementations with correct types.

## Dependencies
It depends on the surrounding GCC type universe for `gcc_options`, `cl_decoded_option`, `location_t`, `vec<const char *>`, `default_options`, and `switchstr`.

## Integration Points
`common-target-def.h` includes this header before target files build `targetm_common`, and `common-target.def` names several of these declarations as default hook providers.

## Risks
The risk here is signature drift. If declarations stop matching the implementations or the generated hook types from `common-target.def`, breakage will surface widely across all common target files.

## Test/Build Signals
Compilation and linkage against the hook defaults are the primary signals. There are no standalone runtime checks in this header.
