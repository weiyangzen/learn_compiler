# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-variant_cc-sibcall-indirect-2.c

## Purpose
This compile-only test checks indirect sibling-call lowering for the vector-to-normal case under `riscv_vector_cc`.

## Important APIs/Data Structures
The file consists of one `riscv_vector_cc` wrapper that receives a function pointer and invokes it. The assembler check distinguishes a direct jump-style tail call from a call/return pair.

## Control Flow
The wrapper body is just `func();`. In the vector-to-vector case GCC is expected to turn that into a single `jr a0`; in the vector-to-normal case it must use `jalr a0` followed by `jr ra` so caller state can still be restored.

## Dependencies
The dependency surface is only the target options and assembler scan directives; there are no headers or runtime helpers.

## Integration Points
This pinpoints the function-pointer version of the same sibling-call policy tested in the direct-call file, where the optimizer cannot rely on a named callee symbol.

## Risks
Indirect-call tail-call bugs are easy to miss because the C body is trivial. The main risk is emitting a tail jump across an ABI boundary that still requires post-call cleanup.

## Test/Build Signals
mode: compile  options: "-march=rv64gcv -mabi=lp64d -O2"  post-compile checks: scan-assembler-times "\\.variant_cc\tf_try_sibcall_v2n_indirect\n" 1; scan-assembler-times "\tjalr\ta0\n" 1; scan-assembler-times "\tjr\tra\n" 1
