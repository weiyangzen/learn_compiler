# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx256_avoid_vec_perm-4.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx256_avoid_vec_perm-4.c` is a compile-only AVX2 intrinsic/code-generation test for avoid vec perm 4. It verifies that GCC lowers the source pattern to the intended x86 instruction forms.

## Important APIs/Data Structures
- Defined functions: `foo`, `foo1`.
- Builtins or intrinsics under test: `__builtin_shufflevector`.
- Vector, mask, or lane-oriented types referenced: `v4di`, `v8si`.
- GCC attributes that affect semantics or codegen: `vector_size(32`.

## Control Flow
The file is structured as small, mostly straight-line helpers (`foo`, `foo1`). Each helper isolates one operand width, mask form, or register constraint so the backend behavior can be checked with focused DejaGnu assertions.

## Dependencies
Direct compile options: `"-mavx2 -O2"`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX2. The final assertions are wired through `dg-final` assembly scans, so mnemonic spelling and operand ordering remain part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, register allocation, or assembler pretty-printing changes. Attribute-driven behavior can regress either in parsing or in backend honor of the attribute contract. Negative assembly scans can fail because of benign mnemonic aliases or newly introduced alternative encodings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mavx2 -O2"`.
- `dg-final` and related checks: 2 parsed final directives; 0 raw assembler scans; 1 counted assembler scans; 1 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
