# Research: sources/gcc/gcc/testsuite/gcc.target/i386/stack-check-17.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/stack-check-17.c` is a compile-only `stack handling` code-generation/regression test. It shapes a narrow source pattern so DejaGnu scan directives can verify instruction selection, ABI decisions, or optimizer output in the i386 backend.

## Important APIs/Data Structures
- Functions present: f3.
- Notable attributes: noreturn.

## Control Flow
Control flow is intentionally minimal. The helper function bodies exist mainly to force GCC to materialize a particular expression, builtin, or ABI case for later assembler/tree/RTL scanning.

## Dependencies
- Headers included directly: none.
- `dg-options`: "-O2 -fstack-clash-protection -mtune=generic -fomit-frame-pointer -mnoreturn-no-callee-saved-registers".
- `dg-require-effective-target`: supports_stack_clash_protection.
- Other DejaGnu directives observed: dg-final, dg-skip-if.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `stack handling` source patterns under the file's fixed options. Assembler scan directives tie the source to exact mnemonic selection or prohibition, so backend combine/reload changes surface immediately.

## Risks
- Scan-based tests are brittle when instruction names, dump formatting, or harmless optimization reshaping changes.
- Stack/guard tests are sensitive to ABI defaults, prologue generation, and platform-specific protector configuration.

## Test/Build Signals
- `dg-do`: compile.
- `dg-options`: "-O2 -fstack-clash-protection -mtune=generic -fomit-frame-pointer -mnoreturn-no-callee-saved-registers".
- `dg-require-effective-target`: supports_stack_clash_protection.
- Scan directives: assembler=0, assembler-times=3, assembler-not=2, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.
