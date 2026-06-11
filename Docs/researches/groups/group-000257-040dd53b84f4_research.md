## `sources/binutils-gdb/gas/testsuite/gas/metag/metacore21ext.s`

Purpose: assembler acceptance test for Meta core 2.1 extension instruction forms. The file is a minimal `.text` sequence that exercises specific operand/register variants and post-increment addressing modes, likely to verify that GAS accepts and encodes these mnemonics on the intended architecture revision.

Important symbols/configuration: there are no labels or directives beyond `.text`; coverage is entirely instruction-driven. The first line tests `MUL D0Re0,D0Ar6,D0Ar2`. The remaining `MOVL` lines probe special source registers or aliases such as `RABZ`, `RAWZ`, `RADZ`, `RABX`, `RAWX`, `RADX`, `RAMX`, and `RAM16X` combined with memory operands like `[D0.1++]`, `[D1.1++]`, `[A0.2++]`. The repeated use of numbered register-bank/address-unit syntax suggests this file is checking parser and encoder support for newly added register names plus auto-increment forms.

Dependencies: depends on GAS Meta target support for these exact mnemonics, register classes, and bracketed post-increment syntax. It also implicitly depends on the testsuite harness comparing successful assembly and, elsewhere, expected encodings or diagnostics.

Integration role: this is a target-specific conformance probe in `gas/testsuite`, likely used to prevent regressions when changing Meta instruction parsing or opcode tables. It complements negative tests by ensuring extension-only operands remain accepted.

Risks: because the file has no comments, expected failures/successes are encoded only by the fact that the source exists; if ISA rules change, the intent may be unclear. The test is also narrow: it samples syntax forms but does not show expected machine code, relocation behavior, or edge cases around invalid increments/register combinations.

Study notes: the strongest signal is operand coverage, not program behavior. Read this as a parser/encoding matrix fragment: one arithmetic op plus several `MOVL` cases spanning `D` and `A` address bases and multiple extension register names.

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
