# Research: sources/gcc/gcc/testsuite/gcc.target/i386/strub-pr118006.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/strub-pr118006.c` is a compile-only `stack scrubbing` target test. It pins backend behavior under fixed target options/effective-target requirements rather than validating a full executable.

## Important APIs/Data Structures
- Functions present: _raw_syscall, privileged_traced_syscall, privileged_traced_raise.
- Builtins under test: __builtin_abort, __builtin_unreachable.
- Notable attributes: noipa.

## Control Flow
The source has little dynamic behavior; each function is a compact pattern carrier for the compiler. `abort` appears 1 time(s), indicating a latent runtime oracle if the file is built as an executable test.

## Dependencies
- Headers included directly: none.
- `dg-options`: "-fstrub=all -O2 -mno-accumulate-outgoing-args".
- `dg-require-effective-target`: strub.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `stack scrubbing` source patterns under the file's fixed options. For runtime cases, the integration boundary is the host feature gate plus intrinsic lowering into executable instructions that preserve the scalar reference model.

## Risks
- The file is small, but it still encodes backend expectations that can shift under optimizer, ABI, or intrinsic-expansion refactors.

## Test/Build Signals
- `dg-do`: compile.
- `dg-options`: "-fstrub=all -O2 -mno-accumulate-outgoing-args".
- `dg-require-effective-target`: strub.
- Scan directives: assembler=0, assembler-times=0, assembler-not=0, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.
