# Research: sources/gcc/gcc/omp-offload.cc

## Purpose
`omp-offload.cc` centralizes GCC middle-end logic that is specific to OpenMP/OpenACC device offloading. It has three broad jobs: discover and register offloadable entities, lower OpenACC loop abstractions and device-specific internal functions, and run several passes that normalize offloaded code before backend expansion.

## Important APIs/Data Structures
- `struct oacc_loop`: hierarchical description of OpenACC loop structure, including parent/child/sibling links, marker calls, per-dimension heads/tails, partition masks, flags, internal abstraction function list, and chunk sizing.
- Global vectors:
  - `offload_funcs`
  - `offload_vars`
  - `offload_ind_funcs`
  These accumulate declarations that must appear in offload tables or symbol records.
- Offload discovery and registration:
  - `oacc_fn_attrib_level`
  - `omp_discover_implicit_declare_target`
  - `omp_finish_file`
  - helper walkers `omp_discover_declare_target_*`
- OpenACC dimension and loop lowering:
  - `oacc_dim_call`
  - `oacc_thread_numbers`
  - `oacc_xform_loop`
  - `oacc_xform_tile`
  - `oacc_parse_default_dims`
  - `oacc_validate_dims`
- OpenACC loop discovery/diagnostics infrastructure:
  - `new_oacc_loop_*`
  - `oacc_loop_discover_walk`
  - `dump_oacc_loop`
  - `inform_oacc_loop`
- Passes registered in this file:
  - `pass_oacc_loop_designation`
  - `pass_oacc_device_lower`
  - `pass_omp_device_lower`
  - `pass_omp_target_link`
- Default target hooks/helpers:
  - `default_goacc_validate_dims`
  - `default_goacc_dim_limit`

## Control Flow
- Front-end / file-scope offload discovery:
  - `omp_discover_implicit_declare_target` scans defined functions, nested functions, and initialized variables.
  - Tree walkers propagate implicit `omp declare target` markings through referenced functions and globals.
  - `omp_finish_file` serializes accumulated offload decls either into named-section tables or backend-recorded symbols.
- OpenACC loop designation:
  - `execute_oacc_loop_designation` discovers loop structure from internal markers, computes used partitioning masks, validates launch dimensions, and emits optimization diagnostics describing assigned loop parallelism.
- OpenACC device lowering:
  - `execute_oacc_device_lower` walks internal OpenACC calls in offloaded functions and rewrites `IFN_GOACC_TILE`, `IFN_GOACC_LOOP`, and reduction abstractions into concrete GIMPLE sequences or target hook calls.
- Generic OpenMP/OpenACC device lowering:
  - `execute_omp_device_lower` rewrites SIMT and offloading-related internal functions, including reverse offload plumbing and various lane/vector-factor queries.
- `omp declare target link` pass:
  - `pass_omp_target_link::execute` nulls function arguments in host-fallback target calls when needed and substitutes `DECL_VALUE_EXPR` for link variables in statement operands.

## Dependencies
- Broad dependency surface across GCC middle-end subsystems: GIMPLE, CFG, SSA, cgraph/varpool, tree walking, target hooks, LTO section naming, diagnostics, options, and context management.
- OpenMP/OpenACC-specific dependencies include `omp-general.h`, `omp-offload.h`, `gomp-constants.h`, internal functions, and target GOACC hooks.
- File-scope offload table emission depends on named section support or `targetm.record_offload_symbol`.
- OpenACC lowering depends on backend hooks for validating dimensions, lowering reductions, and reporting dimension limits.

## Integration Points
- This file is a major integration hub between front ends that attach OpenMP/OpenACC attributes, middle-end passes that manipulate GIMPLE, and targets/backends that know how to execute offloaded code.
- `omp_finish_file` aligns with LTO and offload table emission paths, explicitly referencing `output_offload_tables` behavior in comments.
- `oacc_xform_loop` and `oacc_xform_tile` consume internal functions created earlier by OpenACC expansion and replace them with target-ready scalar computations.
- `pass_omp_device_lower` and `pass_omp_target_link` prepare offloaded functions for later backend expansion and correct handling of `declare target link` variables.
- The header [`sources/gcc/gcc/omp-offload.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/omp-offload.h) exports a subset of this file's global API to the rest of GCC.

## Risks
- The file mixes file-scope metadata emission, function-level lowering, and target-specific behavior, so regressions can affect both compile-time symbol registration and runtime execution semantics.
- Implicit `declare target` discovery mutates attributes while walking aliases, nested functions, and initializer trees; mistakes here can silently over-mark or under-mark offloadable entities.
- Offload table generation has subtle host/device differences, especially for `omp declare target link` variables and LTO/non-LTO symbol availability.
- OpenACC loop lowering is sensitive to partition masks, chunking, and target vector/SIMT capabilities; wrong computations here can change loop bounds, strides, or force-vectorization behavior.
- The code contains many backend hook dependencies. Default hook behavior forces conservative dimensions, so missing target support can significantly degrade performance or semantics.

## Test/Build Signals
- Build signals:
  - multiple pass registrations with explicit required properties and TODO flags
  - successful compilation requires a wide set of GCC core headers and target hooks
- Diagnostic/verification signals:
  - warnings from `oacc_validate_dims` when launch dimensions contradict actual partitioned code
  - dump output from OpenACC loop discovery/assignment
  - assertions around loop markers, alias traversal, and offload metadata handling
- Key pass metadata:
  - `oaccloops`: `PROP_cfg`, finishes with `TODO_update_ssa | TODO_cleanup_cfg`
  - `oaccdevlow`: `PROP_cfg`, finishes with `TODO_update_ssa | TODO_cleanup_cfg`
  - `ompdevlow`: `PROP_cfg`, provides `PROP_gimple_lomp_dev`, finishes with `TODO_update_ssa`
  - `omptargetlink`: `PROP_ssa`, finishes with `TODO_update_ssa`
- There are no embedded unit tests; the file is validated through OpenMP/OpenACC compilation, offload table emission, target hook behavior, and pass-pipeline invariants.
