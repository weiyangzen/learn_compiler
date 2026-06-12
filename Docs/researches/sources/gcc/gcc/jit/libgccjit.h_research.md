# Research: sources/gcc/gcc/jit/libgccjit.h

## Purpose

`libgccjit.h` is the public C header for embedding GCC as a JIT compiler. It defines the stable opaque-handle API, enumerations, feature macros, ABI growth points, and lifecycle rules that client code uses to build IR, compile it in-memory or to disk, inspect results, and opt into newer libgccjit capabilities conditionally.

## Important APIs/Data Structures

- Opaque handle types define the external object model:
  - `gcc_jit_context`, `gcc_jit_result`, `gcc_jit_target_info`
  - `gcc_jit_object`, `gcc_jit_location`, `gcc_jit_type`, `gcc_jit_struct`, `gcc_jit_function_type`, `gcc_jit_vector_type`
  - `gcc_jit_field`, `gcc_jit_function`, `gcc_jit_block`, `gcc_jit_rvalue`, `gcc_jit_lvalue`, `gcc_jit_param`, `gcc_jit_case`, `gcc_jit_extended_asm`, `gcc_jit_timer`
- Core lifecycle APIs:
  - `gcc_jit_context_acquire`, `gcc_jit_context_release`
  - `gcc_jit_context_compile`, `gcc_jit_context_compile_to_file`
  - `gcc_jit_result_get_code`, `gcc_jit_result_get_global`, `gcc_jit_result_release`
- Configuration enums and option setters:
  - `gcc_jit_str_option`, `gcc_jit_int_option`, `gcc_jit_bool_option`
  - specialized post-initial-release option entrypoints such as `gcc_jit_context_set_bool_allow_unreachable_blocks` and `gcc_jit_context_set_bool_use_external_driver`
- IR construction families:
  - types, arrays, structs, unions, function pointer types
  - functions, params, locals, globals
  - constants, casts, binary/unary ops, comparisons, calls
  - block statements and terminators
  - switch/case, vector, attribute, asm, reflection, and target-info support
- ABI/feature macros such as `LIBGCCJIT_HAVE_*` are a major data structure in practice: they let client code detect header-level availability of newer entrypoints at compile time.

## Control Flow

- The header describes a staged client workflow:
  1. Acquire a `gcc_jit_context`.
  2. Configure options and diagnostics/debug behaviors.
  3. Create locations, types, fields, functions, blocks, expressions, and statements.
  4. Compile either to an in-memory result or to an output file kind.
  5. Resolve exported code/globals from the result and eventually release resources.
- The API is intentionally graph-oriented rather than textual:
  - blocks form per-function control-flow graphs
  - functions own blocks and locals
  - contexts own almost all constructed objects
- Nested contexts add another control-flow/lifetime dimension:
  - children inherit options
  - children may reference parent objects
  - parent compilation/results must outlive dependent child results
- Later ABI additions are separated into dedicated functions rather than extending early enums, which preserves binary detectability for newer features.

## Dependencies

- The header itself depends only on lightweight C/C++ headers and portability primitives:
  - `stdint.h`
  - `stdio.h`
  - conditionally `sys/types.h`
- It exposes GCC-facing concepts such as `FILE`, `size_t`, `ssize_t`, `uint64_t`, and C linkage through `extern "C"`, but intentionally hides the C++ implementation classes.
- It assumes downstream linkage against libgccjit and, for advanced features, against a GCC build that actually implements the advertised ABI additions.

## Integration Points

- This header is the contractual boundary for all external libgccjit clients.
- It integrates with:
  - debuggers via `gcc_jit_location` plus `GCC_JIT_BOOL_OPTION_DEBUGINFO`
  - assembler/linker/backend behavior via command-line and driver options
  - GCC dumps and reproducers via dump APIs
  - target-specific codegen via builtin and target-info APIs
  - GCC diagnostic/testing workflows through debug, dump, and timing options
- The feature-test macros are a deliberate integration point for portable consumers targeting multiple libgccjit versions.

## Risks

- The API surface is broad and versioned incrementally, so consumers can easily assume availability of newer entrypoints unless they honor `LIBGCCJIT_HAVE_*` guards.
- Lifetime rules are strict but easy to misuse:
  - most objects die with their context
  - results remain valid after context release
  - child contexts/results have parent ordering constraints
- Some comments explicitly flag unstable or test-oriented interfaces, especially dump capture, so consumers should not depend on exact dump names or output formats.
- The API blends high-level IR construction with low-level target features, attributes, and asm, which increases the chance of backend-specific portability issues.
- Several calls require exact type or ownership relationships, for example field objects matching the struct/union they were created for and constant-expression restrictions for global initializers.

## Test/Build Signals

- The header embeds strong compatibility signals through `LIBGCCJIT_HAVE_*` macros tied to ABI addition numbers.
- Multiple comments explicitly mention intended testing/debugging use:
  - self-contained reproducer generation
  - dump capture by GCC dump name
  - aggressive GC self-check mode
  - timing APIs
- Output and debug knobs expose likely validation hooks in test suites:
  - tree/gimple/code dumping
  - summary dumps
  - intermediate retention
  - logging and output identification
- The presence of version query functions (`gcc_jit_version_major/minor/patchlevel`) is a direct build/runtime adaptation signal for consumers.
