# Research: sources/gcc/gcc/omp-offload.h

## Purpose
`omp-offload.h` exposes the small public interface for GCC middle-end code that needs OpenMP/OpenACC offloading helpers implemented in `omp-offload.cc`. It is the declaration boundary for launch-dimension queries, OpenACC routine attribute decoding, shared global offload-declaration vectors, and file-scope offload discovery/finalization entry points.

## Important APIs/Data Structures
- `int oacc_get_default_dim (int dim)`: returns the configured default size for a given OpenACC dimension.
- `int oacc_get_min_dim (int dim)`: returns the minimum permitted size for a given OpenACC dimension.
- `int oacc_fn_attrib_level (tree attr)`: decodes an OpenACC routine attribute to determine the lowest partitioning level it may use.
- Global vectors exported with GC annotations:
  - `offload_funcs`
  - `offload_vars`
  - `offload_ind_funcs`
- File-level orchestration entry points:
  - `void omp_finish_file (void)`
  - `void omp_discover_implicit_declare_target (void)`

## Control Flow
- The header itself contains no executable logic.
- Consumers use it in two directions:
  - pass code calls `oacc_get_default_dim`, `oacc_get_min_dim`, or `oacc_fn_attrib_level` while reasoning about offloaded functions;
  - file finalization or front-end orchestration code calls `omp_discover_implicit_declare_target` before `omp_finish_file` to discover and then emit offload metadata.
- The exported vectors enable cross-pass accumulation before final file emission.

## Dependencies
- Depends on GCC's `tree` type and garbage-collected vector template declarations being available from included GCC headers in consuming translation units.
- Tightly coupled to the implementations in `omp-offload.cc`; this header is only useful within GCC's internal OpenMP/OpenACC pipeline.

## Integration Points
- Serves as the shared API between `omp-offload.cc` and other passes that must inspect offload configuration or schedule offload finalization.
- In this subset, [`sources/gcc/gcc/omp-oacc-neuter-broadcast.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/omp-oacc-neuter-broadcast.cc) includes this header to query offloaded-function attributes and dimension data.
- The exported vectors are part of GCC's file-level offload metadata accumulation path, feeding either section-based tables or backend symbol recording.

## Risks
- The header exposes mutable global vectors, so initialization order and ownership discipline matter.
- Because the API surface is declaration-only and mostly `tree`-based, incorrect callers can violate invariants without guidance from the header itself.
- Any mismatch between GC annotations or vector declarations here and their definitions in the implementation file would be build-breaking.

## Test/Build Signals
- Build signal: include guard `GCC_OMP_DEVICE_H` prevents multiple inclusion.
- Link/build signal: any user of these declarations will fail quickly if `omp-offload.cc` stops providing compatible definitions.
- There are no self-checks here; validation is indirect through pass compilation, offload metadata generation, and OpenACC lowering paths.
