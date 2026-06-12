# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/bf16/m256bf16/asm-support-darwin.S

## Purpose
- Implements the assembly-side register snapshot and return-capture helpers that the bf16 m256 runtime tests call through WRAP_CALL/WRAP_RET.

## Important APIs/Data Structures
- The assembly file exports the global register-image variables declared in `args.h` and defines the `snapshot` / `snapshot_ret` entry points that populate them.
- Important state includes general-purpose register slots, SIMD save areas, x87 save areas, and the `callthis` trampoline target used by the wrappers.

## Control Flow
- The assembly routines save live register state into exported globals before or after dispatching `callthis`, allowing the C-side test wrappers to inspect call arguments and return values after normal control returns.

## Dependencies
- Runtime behavior depends on the shared register-snapshot harness declared in `args.h` and implemented by the matching `asm-support*.S` file for the same family or subdirectory.

## Integration Points
- This assembly file is the backend half of the `bf16 m256` runtime harness and must stay layout-compatible with the globals and unions declared in the sibling `args.h`.

## Risks
- Assembly maintenance risk is high: symbol naming differs between Darwin and ELF, and any offset mismatch against the C declarations in `args.h` will produce misleading failures across the whole family.

## Test/Build Signals
- Primary signal is successful execution through the family harness: `do_test` completes, assertions stay quiet, and the header-provided `main` returns normally.
