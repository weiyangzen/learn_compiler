# Research: sources/gcc/gcc/testsuite/gcc.target/i386/stc-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/stc-1.c` is a compile-only `status/control flags` code-generation/regression test. It shapes a narrow source pattern so DejaGnu scan directives can verify instruction selection, ABI decisions, or optimizer output in the i386 backend.

## Important APIs/Data Structures
- Functions present: foo, bar, baz.
- Builtins under test: __builtin_ia32_addcarryx_u32.
- Key vector/types/aggregates: u32.

## Control Flow
Control flow is intentionally minimal. The helper function bodies exist mainly to force GCC to materialize a particular expression, builtin, or ABI case for later assembler/tree/RTL scanning.

## Dependencies
- Headers included directly: none.
- `dg-options`: "-O2".
- `dg-require-effective-target`: none.
- Other DejaGnu directives observed: dg-final.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `status/control flags` source patterns under the file's fixed options. Assembler scan directives tie the source to exact mnemonic selection or prohibition, so backend combine/reload changes surface immediately.

## Risks
- Scan-based tests are brittle when instruction names, dump formatting, or harmless optimization reshaping changes.

## Test/Build Signals
- `dg-do`: compile.
- `dg-options`: "-O2".
- `dg-require-effective-target`: none.
- Scan directives: assembler=1, assembler-times=0, assembler-not=0, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.
