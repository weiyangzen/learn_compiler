## `sources/llvm-project/clang/test/OpenMP/atomic_compare_codegen.cpp`

This chunk is a large FileCheck expectation block for Clang OpenMP `atomic compare` code generation. It validates emitted LLVM IR for atomic min/max and compare-exchange operations across scalar types and OpenMP memory orders.

Important visible symbols and patterns:
- `@bar` is checked from entry, with local allocas for signed/unsigned integer families: `CX/UCX`, `SX/USX`, `IX/UIX`, `LX/ULX`, `LLX/ULLX`, plus `float`/`double` variables.
- Atomic update lowering uses `atomicrmw`:
  - signed integer min/max: `atomicrmw min` / `max`
  - unsigned integer min/max: `atomicrmw umin` / `umax`
  - floating min/max: `atomicrmw fmin` / `fmax`
- Atomic compare lowering uses `cmpxchg ptr ...` returning `{ value, i1 }`, followed by `extractvalue` for old value and success flag.
- Captured values are stored into `CV`, `UCV`, `SV`, etc.; success flags are stored into `CR`/`UCR`. Signed `char` result uses `sext i1 to i8`, while unsigned uses `zext i1 to i8`.
- Memory orders checked include `monotonic`, `acq_rel`, `acquire`, `release`, and `seq_cst`. `cmpxchg` checks paired success/failure orderings such as `acq_rel acquire`, `release monotonic`, `acquire acquire`, and `seq_cst seq_cst`.
- `call void @__kmpc_flush(ptr @[[GLOB1]])` is expected after stronger OpenMP atomic forms in the visible checks, notably around `acq_rel`, `release`, and `seq_cst` sequences.

Dependencies and integration role:
- This is a Clang test file using LLVM FileCheck syntax (`// CHECK-NEXT`, `CHECK-LABEL`, named captures like `[[TMP0:%.*]]`).
- It depends on LLVM IR instruction spelling and Clang OpenMP lowering behavior, plus OpenMP runtime flush emission via `__kmpc_flush`.
- Its role is regression coverage for ABI/codegen-relevant behavior: exact IR atomics, alignment, memory ordering, result capture, and conditional control flow around `cmpxchg`.

Risks:
- Very brittle by design: small IR naming, ordering, or canonicalization changes can break many `CHECK-NEXT` lines.
- The huge repeated matrix makes semantic mistakes easy to hide in generated-looking output.
- Any LLVM IR memory-order rule change, OpenMP lowering change, or atomic floating min/max support change would require broad updates.
- Partial chunk begins mid-check and ends mid-`@bar`, so surrounding RUN lines, source pragmas, and full test matrix are not visible.

Study notes:
- Track the repeated pattern by type, signedness, memory order, and capture mode rather than reading linearly.
- For signed vs unsigned, compare `min/max` with `umin/umax` and `icmp slt/sgt` with `icmp ult/ugt`.
- For `cmpxchg`, always inspect both extracted fields: element `0` is old value, element `1` is success.
- Flush placement is one of the key OpenMP-specific assertions in this chunk, separate from plain LLVM atomic ordering.
