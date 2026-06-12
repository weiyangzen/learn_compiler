# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/preserve_none_2.c

## Purpose
- ABI and calling-convention validation for `[[gnu::preserve_none]]`. It centers on top-level functions `f`; key operations through `vector_callee`, `sve_callee`, `sve_preserve_none_callee`, `void`.

## Important APIs/Data Structures
- Defined entry points: `f`
- Referenced external or forward-declared functions: `multi1`, `multi2`, `normal_callee`, `preserve_none_callee`, `vector_callee`, `sve_callee`, `sve_preserve_none_callee`, `void`
- Important data types: `__SVBool_t`
- Compiler builtins or ACLE intrinsics under test: `vector_callee`, `sve_callee`, `sve_preserve_none_callee`, `void`
- Attributes or ABI markers: `gnu::aarch64_vector_pcs, gnu::preserve_none`, `gnu::preserve_none, gnu::aarch64_vector_pcs`, `gnu::preserve_none`, `gnu::aarch64_vector_pcs`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.

## Dependencies
- Harness-supplied build flags: `{ dg-options "" }`
- Referenced call targets or helper APIs: `multi1`, `multi2`, `normal_callee`, `preserve_none_callee`, `vector_callee`, `sve_callee`, `sve_preserve_none_callee`, `void`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Also integrates with ABI-specific backend logic via attributes such as `gnu::aarch64_vector_pcs, gnu::preserve_none`, `gnu::preserve_none, gnu::aarch64_vector_pcs`, `gnu::preserve_none`, `gnu::aarch64_vector_pcs`.

## Risks
- The main risk is backend drift: these small targeted cases encode one intended lowering strategy and may need updates when GCC legitimately changes that strategy.

## Test/Build Signals
- DejaGnu directives: `{ dg-options "" }`; `{ dg-warning {ignoring attribute 'preserve_none' because it conflicts} }`; `{ dg-warning {ignoring attribute 'aarch64_vector_pcs' because it conflicts} }`; `{ dg-error {incompatible pointer type} }`; `{ dg-error {incompatible pointer type} }`; `{ dg-error {incompatible pointer type} }`; `{ dg-error {incompatible pointer type} }`; `{ dg-error {incompatible pointer type} }`; `{ dg-error {incompatible pointer type} }`; `{ dg-error {incompatible pointer type} }`; additional directives omitted
