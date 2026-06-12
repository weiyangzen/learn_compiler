# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-return-run.c

## Purpose
This runtime companion checks that the returned RVV masks, vectors, and tuples from `abi-call-return.c` survive a full call/return round-trip without corruption.

## Important APIs/Data Structures
It reuses the same `check_mask`, `check_data`, `INIT_DATA`, `FOO_MASK`, and `FOO_DATA` pattern as the argument test, but this time the returned RVV value is first captured as a typed local and then written into the test buffer on the caller side.

## Control Flow
For each supported mask or data type, the driver fills a golden buffer, calls `foo_<type>`, stores the returned RVV value back into raw storage, and compares it elementwise or bitwise. `main` iterates all cases and aborts on the first mismatch.

## Dependencies
The runtime depends on `abi-call-return.c`, `riscv_vector.h`, and standard C support for initialization, printing, and abort.

## Integration Points
This is the semantic guardrail for the return-value ABI patterns inspected in the compile-only file.

## Risks
The most likely failures are tuple group mis-ordering, mask packing corruption on return, or disagreement between caller and callee over which register group carries a given RVV return type.

## Test/Build Signals
options: "-O1"  extra directives: abi-call-return.c 
