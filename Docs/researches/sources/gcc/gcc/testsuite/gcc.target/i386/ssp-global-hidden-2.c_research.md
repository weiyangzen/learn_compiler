# Research: sources/gcc/gcc/testsuite/gcc.target/i386/ssp-global-hidden-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/ssp-global-hidden-2.c` is a compile-only `stack protector` code-generation/regression test. It shapes a narrow source pattern so DejaGnu scan directives can verify instruction selection, ABI decisions, or optimizer output in the i386 backend.

## Important APIs/Data Structures
- Functions present: smash.
- Notable attributes: visibility ("hidden".

## Control Flow
Control flow is intentionally minimal. The helper function bodies exist mainly to force GCC to materialize a particular expression, builtin, or ABI case for later assembler/tree/RTL scanning.

## Dependencies
- Headers included directly: <stdint.h>.
- `dg-options`: "-O2 -fPIC -fstack-protector-all -mstack-protector-guard=global".
- `dg-require-effective-target`: none.
- Other DejaGnu directives observed: dg-final.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `stack protector` source patterns under the file's fixed options. Assembler scan directives tie the source to exact mnemonic selection or prohibition, so backend combine/reload changes surface immediately.

## Risks
- Scan-based tests are brittle when instruction names, dump formatting, or harmless optimization reshaping changes.
- Stack/guard tests are sensitive to ABI defaults, prologue generation, and platform-specific protector configuration.

## Test/Build Signals
- `dg-do`: compile { target { fstack_protector && fpic.
- `dg-options`: "-O2 -fPIC -fstack-protector-all -mstack-protector-guard=global".
- `dg-require-effective-target`: none.
- Scan directives: assembler=2, assembler-times=0, assembler-not=2, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.
