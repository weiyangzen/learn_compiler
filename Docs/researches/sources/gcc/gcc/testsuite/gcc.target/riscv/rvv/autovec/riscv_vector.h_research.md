# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/riscv_vector.h

## Purpose
This wrapper isolates GCC RVV tests from the host C library by forcing `stdint-gcc.h` ahead of the real `<riscv_vector.h>`. Its job is not to test vector code generation directly, but to stabilize inclusion semantics for RV32/RV64 tests when the surrounding system headers or multilib setup would otherwise interfere.

## Important APIs/data structures
Macro surface: _GCC_WRAP_STDINT_H, _RISCV_VECTOR_WRAP_H.

## Control flow
Control flow is trivial: the include guard prevents duplicate expansion, `_GCC_WRAP_STDINT_H` redirects integer typedef sourcing, and `#include_next <riscv_vector.h>` forwards to the target header once the wrapper state is established.

## Dependencies
Includes: stdint-gcc.h. RVV behavior depends on the RISC-V vector headers and target-specific backend lowering.

## Integration points
The integration point is every autovec source in this subset that includes `riscv_vector.h` indirectly or expects RVV intrinsic declarations without pulling host libc `stdint.h` behavior into the testsuite. The wrapper sits on the include path rather than being invoked by a function call.

## Risks
A regression here would fan out widely: broken include ordering, guard misuse, or host-header leakage can make many unrelated RVV tests fail or become configuration-sensitive.

## Test/build signals
Visible size signals: 11 source lines, 0 loop construct(s), 0 conditional construct(s), 0 attribute marker(s).
