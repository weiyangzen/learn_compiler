# Research: sources/dtc/tests/data.S

## Purpose
Provides the minimal `.data` section wrapper used when linking DTC `-Oasm` output into an object/shared library. It is glue code that ensures emitted DT assembler lives in the data segment.

## Important APIs/Data Structures
- Contains a single assembler directive, `.data`.
- No callable APIs or named data structures are defined here; its role is section selection for other assembler input.

## Control Flow
- No runtime control flow. The assembler/linker consume this file before any test executes.
- `run_tests.sh` uses it in `asm_to_so()` when creating `<name>.test.so` from generated `.s` output.

## Dependencies
- Depends on the system assembler and linker accepting the simple data-section directive.
- Consumed together with generated assembler from DTC, not meaningful on its own.

## Integration Points
- Referenced directly by `run_tests.sh` in the shared-object generation path used by `asm_tree_dump` and related assembler-backed tests.

## Risks
- Extremely small, but portability still matters: section syntax assumptions are assembler/toolchain specific.
- If the shared-object generation pipeline changes, this file can become stale silently because it has no standalone tests.

## Test/Build Signals
- invoked directly from `tests/run_tests.sh`.
- This file is a fixture/helper; the signal is indirect through the tests that consume it.
