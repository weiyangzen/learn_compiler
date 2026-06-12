# Research: sources/gcc/gcc/omp-builtins.def

## Purpose
This definition file enumerates GCC builtins related to OpenACC, OpenMP, and libgomp/libgoacc runtime entry points. It provides a data-driven catalog that other code expands through macros to register builtin enums, names, signatures, and attributes.

## Important APIs/Data Structures
- Consumed through macro families:
- `DEF_GOACC_BUILTIN`
- `DEF_GOACC_BUILTIN_COMPILER`
- `DEF_GOACC_BUILTIN_ONLY`
- `DEF_GOMP_BUILTIN`
- `DEF_GOMP_BUILTIN_COMPILER`
- Each entry specifies:
- builtin enum name
- external/runtime symbol name
- builtin type descriptor such as `BT_FN_VOID_INT_SIZE_PTR_PTR_PTR`
- attribute list such as `ATTR_NOTHROW_LIST` or `ATTR_CALLBACK_GOMP_LIST`
- Coverage includes:
- OpenACC data/parallel/update/wait/builtin-only helpers
- OpenMP query intrinsics such as `omp_get_thread_num`
- libgomp synchronization/task/loop/sections/target/offload entry points
- allocation and diagnostic helpers such as `GOMP_alloc`, `omp_realloc`, `GOMP_warning`, and `GOMP_error`

## Control Flow
There is no runtime logic in this file. Instead, GCC includes it multiple times with different macro definitions to generate builtin enums, lookup tables, declarations, or front-end/runtime registration code. Ordering matters for some builtin groups; comments explicitly warn not to change the order of `BUILT_IN_GOMP_LOOP_*_START` and `BUILT_IN_GOMP_PARALLEL_LOOP_*` because `omp-low.cc` relies on index arithmetic tied to `enum omp_clause_schedule_kind`.

## Dependencies
- Relies on surrounding includers to define the `DEF_*` macros.
- Depends on builtin type and attribute descriptors defined elsewhere in GCC.
- Tied to `omp-low.cc` and to front ends that do not consume the generic `gcc/builtins.def`, especially Fortran.

## Integration Points
- Central source for builtin registration across OpenMP/OpenACC support.
- Bridges compiler lowering to runtime library symbols in libgomp/libgoacc.
- Shared by multiple front ends, including Fortran, which is why it is separate from `gcc/builtins.def`.

## Risks
- This file is highly order-sensitive for certain builtin families.
- Signature or attribute mismatches can silently miscompile calls or break optimization assumptions.
- As a macro-expanded data file, review burden is high: local edits can affect several generated tables in different ways.

## Test/Build Signals
- Compile signal is successful expansion anywhere this file is included.
- Behavioral signals come from OpenMP/OpenACC parsing, lowering, and runtime call generation tests across C, C++, and Fortran.
- Regressions often appear as wrong builtin IDs, incorrect lowering to runtime symbols, missing callbacks, or optimization bugs due to wrong attributes.
