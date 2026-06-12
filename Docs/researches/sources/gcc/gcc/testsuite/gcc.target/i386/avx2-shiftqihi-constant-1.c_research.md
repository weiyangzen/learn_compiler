# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-shiftqihi-constant-1.c

## Purpose
PR target/95524. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/avx2-shiftqihi-constant-1.c` is a AVX2 GCC i386 testsuite codegen case.

## Important APIs/Data Structures
- Defined functions: `foo_ashiftrt_256`, `foo_ashift_256`, `foo_lshiftrt_256`.
- Vector, mask, or lane-oriented types referenced: `v32qi`.
- GCC attributes that affect semantics or codegen: `noipa`.

## Control Flow
The file is structured as small, mostly straight-line helpers (`foo_ashiftrt_256`, `foo_ashift_256`, `foo_lshiftrt_256`). Each helper isolates one operand width, mask form, or register constraint so the backend behavior can be checked with focused DejaGnu assertions.

## Dependencies
Direct compile options: `"-O2 -mavx2 -mno-avx512f"`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX2. The final assertions are wired through `dg-final` assembly scans, so mnemonic spelling and operand ordering remain part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, register allocation, or assembler pretty-printing changes. Attribute-driven behavior can regress either in parsing or in backend honor of the attribute contract.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mavx2 -mno-avx512f"`.
- `dg-final` and related checks: 6 parsed final directives; 0 raw assembler scans; 6 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
