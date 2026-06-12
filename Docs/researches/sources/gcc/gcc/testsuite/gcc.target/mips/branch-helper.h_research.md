# Research: sources/gcc/gcc/testsuite/gcc.target/mips/branch-helper.h

## Purpose
Defines macro helpers that emit instruction-sized padding blocks with inline assembly. The surrounding MIPS branch-distance tests include this header to manufacture exact forward-branch spans near architectural limits without hand-writing thousands of instructions.

## Important APIs/Data Structures
Macros: `D0`, `D1`, `D2`, `D3`, `D4`, `D5`, `D6`, `D7`.

## Control Flow
There is no runtime control flow in this header. Its macros expand into repeated inline-assembly padding blocks, and the including tests decide where those blocks sit relative to conditional or unconditional branches.

## Dependencies
The file depends primarily on GCC's testsuite harness and the selected target backend; there are no additional in-scope project dependencies.

## Integration Points
Included by the numbered `branch-*.c` tests to create deterministic code-size pressure. If its macros change size, the branch-range expectations in those files become invalid even if their C control flow stays the same.

## Risks
Branch-range tests depend on exact code size, so unrelated instruction-size changes can flip expectations.

## Test/Build Signals
The primary build signal is whether GCC accepts the source under the encoded target options without unexpected diagnostics.
