# Research: sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21-invalid.s

Source group: `group-000257-040dd53b84f4`
Grouped report: `Docs/researches/groups/group-000257-040dd53b84f4_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21-invalid.s`

Purpose: negative assembler test for illegal MetaDSP 2.1 instruction forms. The opening comment, `# Check illegal instructions`, states the file’s role directly.

Important symbols/configuration: `.text` and `_start:` provide a concrete code location, but the semantic focus is on the invalid instructions. The file uses prefix-like op markers `DL`, `DP`, `DN`, and `DZ` before instructions, apparently to test illegal combinations of execution condition/modifier with instruction classes. The invalid forms shown are:
- `DL MOV D1Ar1,#0xff`
- `DP MUL D0Re0, D0Ar6, D0Ar4`
- `DN MUL D0Re0, D0Re0, [D0AR.0+D0ARI.1++]`
- `DZ MUL [D0BW.1], D0Re0, [D0AR.0+D0ARI.1++]`

The final `ADD D1Ar1,D1Ar1,#0xff` is a plain instruction and likely acts as a nearby valid control case so the file is not purely malformed from top to bottom.

Dependencies: depends on GAS MetaDSP parsing, legality checks after parsing, and testsuite machinery that expects diagnostics for the marked-invalid lines. It also depends on support for complex addressing syntax like `[D0AR.0+D0ARI.1++]` and destination forms like `[D0BW.1]`, even if only to reject them in this instruction context.

Integration role: this file guards the assembler’s semantic validation layer, not just tokenization. It ensures that instructions which may look syntactically plausible are still rejected when the architecture forbids the modifier/opcode/operand combination.

Risks: without visible `.d` expected-output data, the exact illegality reason for each line is not self-documenting. The test can become brittle if diagnostic wording changes, and future readers may not know whether the invalidity comes from the `D*` prefix, operand class mismatch, memory destination on `MUL`, or DSP-version restrictions.

Study notes: treat this as a legality matrix sample. The useful contrast is between the intentionally bad prefixed `MOV`/`MUL` forms and the trailing normal `ADD`, which helps indicate the file is meant to isolate instruction-validity checks rather than general parser failure.
