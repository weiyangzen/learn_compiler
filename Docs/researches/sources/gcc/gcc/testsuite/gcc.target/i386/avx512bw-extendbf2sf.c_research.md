# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512bw-extendbf2sf.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512bw-extendbf2sf.c` is a compile-only AVX-512BW intrinsic/code-generation test for extendbf2sf. It verifies that GCC lowers the source pattern to the intended x86 instruction forms.

## Important APIs/Data Structures
- Defined functions: `foo`, `foo2`, `foo3`, `foo_mem`, `foo2_mem`, `foo3_mem`.
- Builtins or intrinsics under test: `__builtin_convertvector`.
- Vector, mask, or lane-oriented types referenced: `v4sf`, `v8sf`, `v16sf`.
- GCC attributes that affect semantics or codegen: `vector_size(16`, `vector_size(32`, `vector_size(64`, `vector_size(8`.

## Control Flow
The file is structured as small, mostly straight-line helpers (`foo`, `foo2`, `foo3`, `foo_mem`, `foo2_mem`, `foo3_mem`). Each helper isolates one operand width, mask form, or register constraint so the backend behavior can be checked with focused DejaGnu assertions.

## Dependencies
Direct compile options: `"-mavx512bw -mavx512vl -O2 -ffast-math"`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX-512BW. The final assertions are wired through `dg-final` assembly scans, so mnemonic spelling and operand ordering remain part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, register allocation, or assembler pretty-printing changes. Attribute-driven behavior can regress either in parsing or in backend honor of the attribute contract.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mavx512bw -mavx512vl -O2 -ffast-math"`.
- `dg-final` and related checks: 1 parsed final directives; 0 raw assembler scans; 1 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
