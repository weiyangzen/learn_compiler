# Research: sources/binutils-gdb/gas/testsuite/gas/metag/metacore21-invalid.s

Source group: `group-000256-f207f08f3d25`
Grouped report: `Docs/researches/groups/group-000256-f207f08f3d25_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metacore21-invalid.s`

Purpose: negative assembler test input for the Meta/MetaCore21 GAS testsuite. The file’s comment and opcode selection show it is meant to feed `as` invalid Meta instructions/addressing forms and verify they are rejected.

Important symbols/configuration:
- `.text` places test cases in the code section.
- `_start:` is only a label anchor; there is no control-flow logic or runtime behavior under test.
- The body is a flat list of intentionally illegal instructions:
  - `SETL`, `SETD`, `ASL`, `GETD`, `SWAP`
  - Invalid operand/register combinations include mixed address-register/data-register forms, duplicated/suspicious memory update syntax like `[D0.0--D0.0]`, and privileged/special-register swaps such as `PC`, `PCX`, `CT.0`.

Dependencies:
- Depends on GAS supporting the Meta target syntax and register naming scheme (`D0.0`, `A0.0`, `PCX`, `CT.0`).
- Depends on surrounding testsuite harness logic elsewhere to assemble this file and match expected diagnostics; no expectations are embedded here.

Integration role:
- Serves as source stimulus for parser/validator coverage in the Meta backend.
- Helps ensure illegal encodings or forbidden operand classes are caught during assembly rather than silently accepted.

Risks:
- This file alone does not document which exact error each line should trigger, so diagnostic intent must be inferred by the paired expectation file/harness.
- Some cases test multiple invalid properties at once, which can make failures less localized if backend validation order changes.
- `_start` may look executable, but the file is not meaningful as runnable code.

Study notes:
- Read each line as a distinct invalidity probe rather than a program.
- The main research value is the operand-shape matrix: memory addressing legality, allowed source/destination register classes, and restrictions on special-register `SWAP`.
- If extending this test style, keep one invalid pattern per line and pair it with explicit expected diagnostics in the harness.
