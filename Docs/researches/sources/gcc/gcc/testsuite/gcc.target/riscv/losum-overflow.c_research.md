# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/losum-overflow.c

## Purpose
This compile-only regression checks that field access to a packed global does not trigger a `%lo(symbol+offset)` overflow bug. The chosen layout makes the problematic offset materialization explicit.

## Important APIs/Data Structures
The file exposes a very small code surface. typedefs: int64_t; structs: S0; functions: `sub`; pragmas: `#pragma pack(push)`, `#pragma pack(1)`, `#pragma pack(pop)`.

## Control Flow
The source is intentionally minimal; control flow mainly exists so the compiler will enter the backend path named by the directive scans.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile options: dg-options: -march=rv32gc -mabi=ilp32 -fno-section-anchors.

## Integration Points
The file integrates with address decomposition for global field references, especially `%lo` emission around alignment-sensitive offsets. The final DejaGNU checks are the observable contract: { dg-final { scan-assembler-not "%lo\\(g_3030\\+4\\)" } }

## Risks
The file uses exact textual scans over assembler, dumps, or macro names, so it is more brittle to backend wording changes than to semantic regressions in generated code. Several checks are negative scans (`scan-...-not`), which means unrelated instruction scheduling or cleanup changes can surface as test failures if they accidentally introduce forbidden text.

## Test/Build Signals
Execution mode: dg-do: compile. Key build options: dg-options: -march=rv32gc -mabi=ilp32 -fno-section-anchors. Positive checks: scan-assembler-not "%lo\\(g_3030\\+4\\)". Negative checks: %lo\\(g_3030\\+4\\).
