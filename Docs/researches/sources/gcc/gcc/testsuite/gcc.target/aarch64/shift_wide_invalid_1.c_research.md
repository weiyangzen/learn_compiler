# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/shift_wide_invalid_1.c

## Purpose
- AArch64 target-specific test coverage for `shift_wide_invalid_1.c`; the source comment describes it as these contain undefined behavior but may trigger edge cases in the vector shift patterns. We don't check for their generation, we only care about not ICEing.. It centers on top-level functions `foo_di`, `foo_si`.

## Important APIs/Data Structures
- Defined entry points: `foo_di`, `foo_si`
- Referenced external or forward-declared functions: `force_simd_di`, `force_simd_si`
- Macro-level contract: `#define force_simd_di(v) asm volatile ("mov %d0, %1.d[0]" : "=w"(v) : "w"(v) :)`; `#define force_simd_si(v) asm volatile ("mov %s0, %1.s[0]" : "=w"(v) : "w"(v) :)`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O" }`
- Referenced call targets or helper APIs: `force_simd_di`, `force_simd_si`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- The main risk is backend drift: these small targeted cases encode one intended lowering strategy and may need updates when GCC legitimately changes that strategy.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O" }`; `{ dg-warning "right shift count >= width of type" }`; `{ dg-warning "right shift count >= width of type" }`
- The source contains 2 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
