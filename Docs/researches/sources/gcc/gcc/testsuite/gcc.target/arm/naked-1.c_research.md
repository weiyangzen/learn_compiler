# Research: sources/gcc/gcc/testsuite/gcc.target/arm/naked-1.c

## Purpose
Check that function arguments aren't assigned and copied to stack slots in naked functions. This usually happens at -O0 (presumably for better debugging), but is highly undesirable if we haven't created a stack frame. In practice, `sources/gcc/gcc/testsuite/gcc.target/arm/naked-1.c` is a GCC testsuite case for Arm target code generation, lowering, or execution behavior.

## Important APIs/data structures
Key headers are none. primary vector or predicate types include none. the file directly exercises intrinsics or helpers such as none.

## Control flow
Each top-level function in the file (__attribute__) is intentionally small: it forwards arguments to a single intrinsic or builtin form so the backend emits a predictable instruction sequence for the surrounding regex checks.

## Dependencies
The test depends on DejaGnu effective-target gates none, compile options "-O0", and headers/helpers none. Those dependencies ensure the file is only compiled or run when the selected GCC configuration exposes Arm target support.

## Integration points
The file integrates with the GCC target testsuite through DejaGnu `dg-*` directives, target option fragments, and final scan checks. Additional `scan-assembler*` directives connect the source to post-compilation assembly inspection, often to reject `__ARM_undef` or count a specific opcode.

## Risks
The main maintenance risk is brittleness in the expected assembly text: backend scheduling, register allocation, or mnemonic spelling changes can break the regex without changing semantics. Negative scans such as `scan-assembler-not` are especially sensitive to unrelated codegen noise or new fallback sequences.

## Test/build signals
Build/run mode is `compile` with effective-target gates none and option fragments "-O0". Post-build signals are counts of `check-function-bodies=0`, `scan-assembler=2`, `scan-assembler-times=0`, `scan-assembler-not=1`, and diagnostics `dg-error=0`, `dg-warning=0`.
