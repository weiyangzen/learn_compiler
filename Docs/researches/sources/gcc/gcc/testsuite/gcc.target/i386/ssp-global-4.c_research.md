# Research: sources/gcc/gcc/testsuite/gcc.target/i386/ssp-global-4.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/ssp-global-4.c` is a diagnostic-focused `stack protector` test that provokes a specific warning or error path and treats the emitted message as the contract.

## Important APIs/Data Structures
- Functions present: smash.

## Control Flow
The file drives the compiler into a narrow invalid or unsupported configuration and then relies on DejaGnu message matching. Runtime execution is irrelevant; the diagnostic itself is the pass/fail signal.

## Dependencies
- Headers included directly: none.
- `dg-options`: "-O2 -fstack-protector-all -mstack-protector-guard=global".
- `dg-require-effective-target`: none.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `stack protector` source patterns under the file's fixed options. For runtime cases, the integration boundary is the host feature gate plus intrinsic lowering into executable instructions that preserve the scalar reference model.

## Risks
- Stack/guard tests are sensitive to ABI defaults, prologue generation, and platform-specific protector configuration.
- Diagnostic wording changes can break the test even when the underlying compiler behavior is still correct.

## Test/Build Signals
- `dg-do`: compile { target fstack_protector.
- `dg-options`: "-O2 -fstack-protector-all -mstack-protector-guard=global".
- `dg-require-effective-target`: none.
- Scan directives: assembler=0, assembler-times=0, assembler-not=0, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=1.
