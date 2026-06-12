# Research: sources/gcc/gcc/jit/libgccjit.cc

## Purpose

`libgccjit.cc` is the C API implementation layer for libgccjit. It exposes the public `gcc_jit_*` entrypoints declared in `libgccjit.h`, maps opaque C handles onto GCC C++ recording/result/target classes, performs aggressive API-boundary validation, logs calls, and forwards real work into lower-level JIT subsystems such as `jit-recording.cc`, `jit-result.cc`, and target support code.

## Important APIs/Data Structures

- Opaque API types are materialized here as thin subclasses of internal C++ types:
  - `gcc_jit_context` -> `gcc::jit::recording::context`
  - `gcc_jit_result` -> `gcc::jit::result`
  - `gcc_jit_target_info` -> `target_info`
  - `gcc_jit_object` and descendants -> recording IR nodes such as `type`, `function`, `block`, `rvalue`, `lvalue`, `case_`, and `extended_asm`
- Error-handling macros are central infrastructure:
  - `RETURN_VAL_IF_FAIL*`, `RETURN_NULL_IF_FAIL*`, `RETURN_IF_FAIL*`
  - `RETURN_IF_NOT_VALID_BLOCK` and `RETURN_NULL_IF_NOT_VALID_BLOCK`
  These macros enforce null checks, enum-range checks, type compatibility checks, and block validity checks while reporting through `jit_error`.
- `jit_error` is the local reporting adapter. If a context exists it routes errors into `context::add_error_va`; otherwise it falls back to `stderr`.
- `compatible_types` and `gcc_jit_compatible_types` expose type write-compatibility based on `type::accepts_writes_from`.
- The public API families implemented here include:
  - context lifecycle and options
  - type/field/struct/union/function construction
  - rvalue/lvalue expression building
  - block and control-flow construction
  - compilation and result lookup
  - timing, reflection, attributes, vector operations, asm support, and target-info queries

## Control Flow

- Almost every public entrypoint follows the same pattern:
  1. Validate pointers, enum values, and local invariants using the `RETURN_*` macros.
  2. Log the call via `JIT_LOG_FUNC` or `ctxt->log`.
  3. Delegate to a method on an internal C++ object.
- Context lifecycle:
  - `gcc_jit_context_acquire` allocates a top-level `gcc_jit_context`.
  - `gcc_jit_context_new_child_context` creates a nested recording context with parent linkage.
  - `gcc_jit_context_release` deletes the context after validation.
- IR construction:
  - Constructors such as `gcc_jit_context_new_function`, `gcc_jit_context_new_field`, `gcc_jit_context_new_call`, and block terminators validate operands and then record the operation into the recording layer.
  - Switch construction has a more involved path with `case_range_validator`, destination validation, duplicate/overlap checks, and integer-range handling before creating the terminating switch.
- Compilation:
  - `gcc_jit_context_compile` validates and calls `ctxt->compile()`, returning a `gcc_jit_result`.
  - `gcc_jit_context_compile_to_file` validates `output_kind` and `output_path`, then delegates to `ctxt->compile_to_file`.
  - `gcc_jit_result_get_code` and `gcc_jit_result_get_global` query the loaded result object for exported symbols.
  - `gcc_jit_result_release` deletes the result wrapper.
- Several functions are explicitly documented as thin wrappers whose substantive implementation lives elsewhere, especially in `jit-recording.cc` and `jit-result.cc`.

## Dependencies

- Direct includes show dependence on GCC core runtime and JIT internals:
  - `config.h`, `system.h`, `coretypes.h`
  - `timevar.h`, `typed-splay-tree.h`, `cppbuiltin.h`
  - `libgccjit.h`
  - `jit-recording.h`, `jit-result.h`, `jit-target.h`
- The implementation assumes the behavior of many virtual methods in internal recording objects, for example type compatibility, block validity, function/type reflection, and compile orchestration.
- Logging and diagnostics depend on context/logger facilities supplied by the internal JIT classes rather than being implemented independently here.

## Integration Points

- This file is the ABI-facing bridge between external C clients and GCC’s internal C++ JIT pipeline.
- It relies on `libgccjit.h` for the public function contracts and on the recording layer for persistent IR objects.
- `gcc_jit_context_compile` and `gcc_jit_context_compile_to_file` hand off into the compile pipeline described more narratively in `notes.txt`.
- Result accessors integrate with dynamic symbol lookup performed by `gcc::jit::result`.
- Target-info APIs integrate with `jit-target.h` abstractions for architecture and feature discovery.
- Dump/reproducer/logging/timing APIs support the library’s own debugging and testing infrastructure, not just end-user compilation.

## Risks

- The file is large and monolithic, so API-surface changes can easily introduce inconsistent validation or logging behavior across entrypoints.
- Correctness depends on wrapper validation matching lower-level expectations; mismatches could produce late failures in recording or playback.
- Many APIs return internal pointers or strings with context-bound lifetimes; misuse by callers after `context_release` or `result_release` is a sharp edge.
- Child-context rules are subtle: parent objects may be referenced by children, but compile/release ordering matters and can fail semantically rather than syntactically.
- Switch validation logic is nontrivial and sensitive to integer typing and range overlap, making it a likely source of edge-case regressions.
- Some APIs are marked as less stable or primarily for testing, especially dump capture, so external consumers may overfit to internal behavior.

## Test/Build Signals

- The comments repeatedly identify real implementation backends in `jit-recording.cc` and `jit-result.cc`, which is a signal that this file is mostly a validated wrapper layer rather than the entire JIT engine.
- Option APIs expose debug/build signals such as:
  - `GCC_JIT_BOOL_OPTION_DUMP_INITIAL_TREE`
  - `GCC_JIT_BOOL_OPTION_DUMP_INITIAL_GIMPLE`
  - `GCC_JIT_BOOL_OPTION_DUMP_GENERATED_CODE`
  - `GCC_JIT_BOOL_OPTION_DUMP_SUMMARY`
  - `GCC_JIT_BOOL_OPTION_KEEP_INTERMEDIATES`
- `gcc_jit_context_enable_dump`, `gcc_jit_context_dump_to_file`, and `gcc_jit_context_dump_reproducer_to_file` are explicit hooks for debugging and test reproduction.
- The timing API (`gcc_jit_timer_*`) and version/feature macros provide compatibility and instrumentation signals useful for tests that need to adapt to ABI growth.
