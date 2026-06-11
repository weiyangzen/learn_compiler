## `sources/llvm-project/clang/test/OpenMP/atomic_compare_codegen.cpp`

Partial chunk of a Clang OpenMP codegen test, consisting almost entirely of `// CHECK-NEXT:` FileCheck expectations for generated LLVM IR. The visible purpose is to verify lowering of OpenMP atomic compare forms across integer widths and signedness.

Important checked IR patterns:
- Atomic min/max lowering uses `atomicrmw min/max` for signed values and `atomicrmw umin/umax` for unsigned values.
- Equality-style compare/update lowering uses `cmpxchg`, then `extractvalue` to read both the old value and success flag.
- Capture forms store either the previous/effective value into `*V` variables or the compare success result into `*R` variables.
- Signed result variables use `sext i1` into `i16`, `i32`, or `i64`; unsigned result variables use `zext i1`.
- Memory orders covered in this chunk include `monotonic`, `acq_rel acquire`, `acquire acquire`, `release monotonic`, and `seq_cst seq_cst`.
- Stronger OpenMP atomic forms are paired with explicit `call void @__kmpc_flush(ptr @[[GLOB1]])`.

Visible symbolic families:
- Signed short: `SX`, `SE`, `SD`, `SV`, `SR`, `i16`, align 2.
- Unsigned short: `USX`, `USE`, `USD`, `USV`, `USR`, `i16`, align 2.
- Signed int: `IX`, `IE`, `ID`, `IV`, `IR`, `i32`, align 4.
- Unsigned int: `UIX`, `UIE`, `UID`, `UIV`, `UIR`, `i32`, align 4.
- Signed long-like block: `LX`, `LE`, `LD`, `LV`, `LR`, `i64`, align 8.
- The chunk ends mid-`cmpxchg` in the `i64 seq_cst` section, so later expectations are not visible.

Integration role: this file participates in LLVM/Clang’s regression test suite. It pins the exact LLVM IR sequence emitted for OpenMP atomic compare codegen, especially signedness-sensitive atomic operations, capture semantics, memory-order mapping, alignment, and runtime flush insertion.

Risks:
- Very brittle by design: `CHECK-NEXT` requires exact instruction order, temporary structure, labels like `sx.atomic.cont`, and inserted flush locations.
- Small codegen refactors can invalidate many checks even if behavior remains equivalent.
- The signed/unsigned distinction is easy to regress: `min/max` vs `umin/umax`, `icmp slt/sgt` vs `icmp ult/ugt`, and `sext` vs `zext` are all explicitly asserted.
- Memory-order lowering is heavily tested; incorrect failure ordering for `cmpxchg` would be caught here.

Study notes:
- For compare-capture lowering, watch the pattern `cmpxchg -> extract old value -> extract success flag -> select/branch/store`.
- For min/max capture, the old value from `atomicrmw` is compared against the input to compute the captured semantic value.
- `__kmpc_flush` appears after many non-monotonic or sequentially consistent OpenMP atomic regions in this visible chunk.
