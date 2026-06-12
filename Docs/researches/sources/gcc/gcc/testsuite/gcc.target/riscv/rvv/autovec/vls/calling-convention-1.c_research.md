# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/calling-convention-1.c

## Purpose
This compile-only ABI test stresses how GCC passes and returns scalable RVV vectors for int8_t and byte-vector families when a function returns one vector and accepts zero through nine vector arguments of the same family.

## Important APIs/Data Structures
- The file includes `def.h` and expands `DEF_RET1_ARG0` through `DEF_RET1_ARG9` across many vector sizes.
- Tiny vectors are expected to travel through integer registers and stack spills, while larger vectors are returned indirectly through memory.
- For large returns the final scans look for `vse8.v` stores into the hidden result pointer.

## Control Flow
Preprocessor expansion creates one function for each argument count and vector size. GCC then lowers each ABI case, and the test inspects the final assembly to ensure the smallest cases use the expected scalar loads/stores while larger cases switch to RVV memory-return form. In this family, the small-vector rule is: RV64 GPR loads/stores and byte spills for tiny vectors.

## Dependencies
- Includes "def.h".
- Requires scalable RVV mode via `-mrvv-vector-bits=scalable`.
- Uses LP64D ABI throughout these files; file 5 additionally requires `zvfh` for `_Float16` vectors.
- Relies on stable unscheduled assembly so spill/load counts remain matchable.

## Integration Points
These files are direct GCC ABI regression tests. They connect the vector type families defined in `def.h` with concrete expectations about how the RISC-V backend maps those values onto registers, stack slots, and hidden return buffers.

## Risks
- Exact spill/load counts are inherently ABI- and backend-implementation-sensitive.
- The generated function set is very large, so a single backend change can fail many scans at once.
- There is no runtime semantic check in this file; only calling-convention shape is validated.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gcv_zvl4096b -mrvv-vector-bits=scalable -mabi=lp64d -O3 -fno-schedule-insns2 -mrvv-max-lmul=m8" } */`
- `/* { dg-final { scan-assembler-times {lbu\s+a0,\s*[0-9]+\(sp\)} 8 } } */`
- `/* { dg-final { scan-assembler-times {sb\s+a[0-7],\s*[0-9]+\(sp\)} 43 } } */`
- `/* { dg-final { scan-assembler-times {lhu\s+a0,\s*[0-9]+\(sp\)} 8 } } */`
- `/* { dg-final { scan-assembler-times {sh\s+a[0-7],\s*[0-9]+\(sp\)} 43 } } */`
- `/* { dg-final { scan-assembler-times {lw\s+a0,\s*[0-9]+\(sp\)} 8 } } */`
- `/* { dg-final { scan-assembler-times {sw\s+a[0-7],\s*[0-9]+\(sp\)} 43 } } */`
- `/* { dg-final { scan-assembler-times {ld\s+a[0-1],\s*[0-9]+\(sp\)} 24 } } */`
- `/* { dg-final { scan-assembler-times {sd\s+a[0-7],\s*[0-9]+\(sp\)} 103 } } */`
- `/* { dg-final { scan-assembler-times {vse8.v\s+v[0-9],\s*[0-9]+\(a0\)} 80 } } */`
