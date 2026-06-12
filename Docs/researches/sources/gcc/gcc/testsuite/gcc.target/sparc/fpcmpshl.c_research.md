# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/fpcmpshl.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `test_fpcmple8shl`, `test_fpcmpgt8shl`, `test_fpcmpeq8shl`, `test_fpcmpne8shl`, `test_fpcmple16shl`, `test_fpcmpgt16shl`, `test_fpcmpeq16shl`, `test_fpcmpne16shl`, `test_fpcmple32shl`, `test_fpcmpgt32shl`, and 2 more.
- Builtins/APIs under test: `__builtin_vis_fpcmpeq16shl`, `__builtin_vis_fpcmpeq32shl`, `__builtin_vis_fpcmpeq8shl`, `__builtin_vis_fpcmpgt16shl`, `__builtin_vis_fpcmpgt32shl`, `__builtin_vis_fpcmpgt8shl`, `__builtin_vis_fpcmple16shl`, `__builtin_vis_fpcmple32shl`, `__builtin_vis_fpcmple8shl`, `__builtin_vis_fpcmpne16shl`, `__builtin_vis_fpcmpne32shl`, `__builtin_vis_fpcmpne8shl`.
- Important data structures: GNU vector types via `vector_size` attributes.
- Attributes/signatures that matter for lowering: `vector_size(8`.

## Control Flow
- Control enters through `test_fpcmple8shl`, `test_fpcmpgt8shl`, `test_fpcmpeq8shl`, `test_fpcmpne8shl` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-mvis4b"`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_vis_fpcmpeq16shl`, `__builtin_vis_fpcmpeq32shl`, `__builtin_vis_fpcmpeq8shl`, `__builtin_vis_fpcmpgt16shl`, `__builtin_vis_fpcmpgt32shl`, `__builtin_vis_fpcmpgt8shl`, `__builtin_vis_fpcmple16shl`, `__builtin_vis_fpcmple32shl`, `__builtin_vis_fpcmple8shl`, `__builtin_vis_fpcmpne16shl`, and 2 more, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `fpcmple8shl %`, `fpcmpgt8shl %`, `fpcmpeq8shl %`, `fpcmpne8shl %`, `fpcmple16shl %`, `fpcmpgt16shl %`, and 6 more.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-mvis4b"`.
- Final validation signals: `scan-assembler` on `fpcmple8shl %`; `scan-assembler` on `fpcmpgt8shl %`; `scan-assembler` on `fpcmpeq8shl %`; `scan-assembler` on `fpcmpne8shl %`; `scan-assembler` on `fpcmple16shl %`; `scan-assembler` on `fpcmpgt16shl %`; `scan-assembler` on `fpcmpeq16shl %`; `scan-assembler` on `fpcmpne16shl %`; `scan-assembler` on `fpcmple32shl %`; `scan-assembler` on `fpcmpgt32shl %`; `scan-assembler` on `fpcmpeq32shl %`; `scan-assembler` on `fpcmpne32shl %`.
