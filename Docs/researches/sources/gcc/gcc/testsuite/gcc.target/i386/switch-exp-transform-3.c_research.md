# Research: sources/gcc/gcc/testsuite/gcc.target/i386/switch-exp-transform-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/switch-exp-transform-3.c` is a compile-only `switch lowering` code-generation/regression test. It shapes a narrow source pattern so DejaGnu scan directives can verify instruction selection, ABI decisions, or optimizer output in the i386 backend. The leading comment highlights: Checks that the exponential index transformation is done for all these types of the index variable: - (unsigned) char - (unsigned) short - (unsigned) int - (unsigned) long - (unsigned) long long.

## Important APIs/Data Structures
- Functions present: unopt_char, unopt_unsigned_char, unopt_short, unopt_unsigned_short, unopt_int, unopt_unsigned_int, unopt_long, unopt_unsigned_long, unopt_long_long, unopt_unsigned_long_long.

## Control Flow
Control flow is intentionally minimal. The helper function bodies exist mainly to force GCC to materialize a particular expression, builtin, or ABI case for later assembler/tree/RTL scanning.

## Dependencies
- Headers included directly: none.
- `dg-options`: "-O2 -fdump-tree-switchconv -mbmi".
- `dg-require-effective-target`: none.
- Other DejaGnu directives observed: dg-final.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `switch lowering` source patterns under the file's fixed options. For runtime cases, the integration boundary is the host feature gate plus intrinsic lowering into executable instructions that preserve the scalar reference model.

## Risks
- Scan-based tests are brittle when instruction names, dump formatting, or harmless optimization reshaping changes.

## Test/Build Signals
- `dg-do`: compile.
- `dg-options`: "-O2 -fdump-tree-switchconv -mbmi".
- `dg-require-effective-target`: none.
- Scan directives: assembler=0, assembler-times=0, assembler-not=0, tree=0, tree-times=2, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.
