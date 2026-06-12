# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/m512h/test_passing_structs.c

## Purpose
This runtime ABI test checks how small homogeneous vector-containing structs and larger multi-member structs are passed in the `AVX512FP16 m512h` sub-suite. It distinguishes between register passing for simple single-member aggregates and stack passing for larger two-member aggregates.

## Important APIs/Data Structures
Key data structures are `struct IntegerRegisters`, `struct FloatRegisters`, `struct m512_struct`, `struct m512h_struct`, `struct m512_2_struct`, `struct m512h_2_struct`, `struct is`, `struct m512_struct`, `struct m512_struct`, `struct m512_struct`, `struct m512_struct`, `struct m512_struct`, `struct m512_struct`, `struct m512_struct`, `struct m512_struct`, `struct m512h_struct`, `struct m512h_struct`, `struct m512h_struct`, `struct m512h_struct`, `struct m512h_struct`, `struct m512h_struct`, `struct m512h_struct`, `struct m512h_struct`, `struct m512_2_struct`, `struct m512h_2_struct`, `struct m512_struct`, `struct m512h_struct`, `struct m512_2_struct`, `struct m512h_2_struct`, along with the checking helpers `check_struct_passing1, check_struct_passing1h, check_struct_passing2, check_struct_passing2h` and the snapshot state in `fregs`/`rsp`.

## Control Flow
The test fills aggregate instances with identifiable vector values, preloads the expected floating/vector register snapshot for the register-passed cases, and invokes wrapped helpers that either compare register contents or assert exact stack-slot addresses for the larger aggregate. The suite entry point then runs both the register and stack cases before returning.

## Dependencies
Dependencies include "avx512fp16-zmm-check.h", "args.h", the local `args.h`, and the assembly snapshot support that records both vector registers and the stack pointer.

## Integration Points
These files connect raw vector argument classification to aggregate ABI rules. They are important because aggregate passing rules are usually where calling-convention implementations diverge from the simpler scalar/vector cases.

## Risks
The stack assertions hard-code offsets from `rsp`, so they are vulnerable to any change in stack framing, red-zone assumptions, or the wrapper implementation. They also assume the aggregates are classified consistently across compiler versions.

## Test/Build Signals
A passing run produces no assertion failures. The strongest in-source signals are the register-content checks for single-member structs and the explicit `rsp+offset` assertions for the larger aggregates.
