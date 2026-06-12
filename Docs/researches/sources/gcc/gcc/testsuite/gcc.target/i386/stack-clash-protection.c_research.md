# Research: sources/gcc/gcc/testsuite/gcc.target/i386/stack-clash-protection.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/stack-clash-protection.c` is a compile-only `stack handling` target test. It pins backend behavior under fixed target options/effective-target requirements rather than validating a full executable.

## Important APIs/Data Structures
- Functions present: expand.
- Key vector/types/aggregates: CharType, State.

## Control Flow
The source has little dynamic behavior; each function is a compact pattern carrier for the compiler. It still contains 1 loop construct(s), which suggests the pattern was easiest to express with small iteration rather than repeated statements.

## Dependencies
- Headers included directly: none.
- `dg-options`: "-O2 -fstack-clash-protection".
- `dg-require-effective-target`: none.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `stack handling` source patterns under the file's fixed options. For runtime cases, the integration boundary is the host feature gate plus intrinsic lowering into executable instructions that preserve the scalar reference model.

## Risks
- Stack/guard tests are sensitive to ABI defaults, prologue generation, and platform-specific protector configuration.

## Test/Build Signals
- `dg-do`: compile.
- `dg-options`: "-O2 -fstack-clash-protection".
- `dg-require-effective-target`: none.
- Scan directives: assembler=0, assembler-times=0, assembler-not=0, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.
