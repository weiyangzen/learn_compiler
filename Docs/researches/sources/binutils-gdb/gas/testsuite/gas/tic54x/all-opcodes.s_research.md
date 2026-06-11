# Research: sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`
Chunk count: 15

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00001-of-00015_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00002-of-00015_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00003-of-00015_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00004-of-00015_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00005-of-00015_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00006-of-00015_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00007-of-00015_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00008-of-00015_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00009-of-00015_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00010-of-00015_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00011-of-00015_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00012-of-00015_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00013-of-00015_research.md` |
| 14 | 3407872-3670016 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00014-of-00015_research.md` |
| 15 | 3670016-3745941 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s/chunk-ae49a92af099-00015-of-00015_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ae49a92af099-00001-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

- Purpose: this chunk is an exhaustive TI C54x GAS assembler test source. It enumerates legal mnemonic/operand combinations rather than implementing program logic. The file is structured as a coverage matrix for opcode parsing and encoding.
- Visible structure: a `.title` directive and a single `start:` label introduce long opcode families. Each family is preceded by a comment like `; ADD16smem_I ... : 720`, which documents the operand form and the intended case count.
- Important symbols and syntax:
  - Registers/accumulators: `A`, `B`, `ASM`, `AR0`-`AR7`.
  - Addressing forms: `*ARn`, `*ARn-`, `*ARn+`, `*ARn-0B`, `*ARn+0B`, `*ARn-%`, `*ARn+0%`, `*ARn(offset)`, `*+ARn(offset)`, `*(addr)`, and `%`-suffixed variants.
  - Immediate/small-memory operands: `#...h` and byte/word-like hex literals such as `00h`, `0Bh`.
  - Shift/immediate fields: `16`, signed shifts `-16..15`, and variants where shift is omitted.
- Opcode coverage visible in this chunk:
  - `ABDST` exhaustively combines X/Y memory operands, especially `AR2`-`AR5`.
  - `ABS` covers accumulator source/destination permutations.
  - `ADD` is expanded across many operand classes: immediate, small memory, indirect memory, shift forms, and extended addressing.
  - `ADDC`, `ADDM`, `ADDS` similarly exercise direct and indirect operand families.
- Dependencies and integration role: this source depends on GAS understanding C54x-specific operand grammar and encoding rules. Its role is to drive assembler-side regression coverage for mnemonic recognition, operand validation, and emission across dense addressing-mode combinations.
- Risks and maintenance concerns:
  - The file is highly repetitive and hand-expanded; edits are error-prone.
  - Commented counts can silently drift from the actual number of emitted cases.
  - Because operands differ by tiny syntax changes (`+0`, `+0%`, `+0B`, `*+ARn(...)`), parser regressions may be localized and hard to spot by inspection.
  - The chunk is only a partial view, so completeness of opcode family coverage cannot be judged from this excerpt alone.
- Study notes:
  - Treat comments as the spec for each operand class.
  - The major thing being tested is assembler syntax surface area, not runtime behavior.
  - The extended-addressing additions called out in the file header are visible in forms like indexed `*ARn(offset)`, `*+ARn(offset)`, and `%` variants.
  - If investigating a backend bug, search for the exact mnemonic family and then compare which addressing variants are present or missing within that family.

### Chunk 2: `chunk-ae49a92af099-00002-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is a dense operand-coverage block for the `ADD` instruction in the TIC54X GAS testsuite source. It systematically enumerates addressing-mode and operand-form combinations rather than implementing algorithmic behavior. The visible span walks through `AR2`, `AR3`, and `AR4` memory operands and varies suffixes such as plain indirect (`*ARn`), auto-inc/dec (`*ARn+`, `*ARn-`), zero-offset forms (`*ARn+0`, `*ARn-0`, `*ARn+0B`, `*ARn-0B`), modulo-style `%` variants, and explicit displacement/address forms like `*ARn(00B8Dh)` and absolute `*(010F7h)`.

Important visible symbols are really operand grammars, not labels: accumulators `A` and `B`, the repeated small signed literal field ranging from `-16` through `15`, register-indirect bases `AR2`/`AR3`/`AR4`, and suffixed addressing decorations `0B`, `%`, `+`, `-`, and parenthesized hex offsets. The repeated 3- and 4-operand spellings such as `ADD *AR3, A`, `ADD *AR3, B, A`, and `ADD *AR3, -16, B, B` suggest this file is validating parser and encoder acceptance across many legal syntactic variants, including destination accumulator selection and an extra encoded small-immediate field. Semicolon comments with monotonically increasing numbers appear to be generated case IDs or line IDs for traceability.

Dependencies visible from the chunk are the TIC54X assembler frontend and opcode encoder that must recognize these exact spellings; by path and content, this source integrates as testsuite input for the GNU assembler TIC54X target. Its role is ABI/binary-tooling relevant because it exercises instruction encoding space, especially operand decoding boundaries and alternate addressing syntaxes that are easy for an assembler backend to misparse or misencode.

Main risks in this section are maintenance and diagnostic quality rather than logic bugs in the file itself. The matrix is highly repetitive, so accidental omissions, duplicated rows, or malformed one-off variants are hard to spot by eye. Because the chunk is generated-looking and comment IDs are sequential, manual edits would be risky unless regenerated consistently. Study notes: read this as a coverage table, not hand-written assembly; track dimensions as `(base register) x (addressing suffix) x (optional small literal -16..15) x (A/B operand variants)`. The visible progression strongly suggests the file is intended to exhaustively probe opcode forms, so gaps or asymmetries between address-mode families are the most useful thing to check when reviewing adjacent chunks.

### Chunk 3: `chunk-ae49a92af099-00003-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s` (chunk)

This chunk is an exhaustive opcode-enumeration slice for the TIC54X GAS testsuite. It systematically emits `ADD` instruction forms over many operand/addressing combinations, indicating the file’s purpose is coverage of assembler parsing and encoding acceptance rather than algorithmic behavior.

Important visible symbols and operand families:
- Registers/accumulators: `AR5`, `AR6`, `AR7`, `A`, `B`.
- Addressing forms exercised here:
  - Absolute/direct memory: `*(0117Ch)`, `*(0140Fh)`, etc.
  - Register indirect: `*ARn`
  - Auto update: `*ARn-`, `*ARn+`
  - Short indexed variants: `*ARn-0B`, `*ARn-0`, `*ARn+0`, `*ARn+0B`
  - Modulo/circular variants: `*ARn-%`, `*ARn-0%`, `*ARn+%`, `*ARn+0%`
  - Displacement forms: `*ARn(imm16)`, `*+ARn(imm16)`, `*+ARn(imm16)%`
- Immediate range coverage: every signed literal from `-16` through `15`.
- Destination/source accumulator permutations: forms like `ADD ..., A, A`, `ADD ..., A, B`, `ADD ..., B, A`, `ADD ..., B, B`, plus shorter forms omitting the final accumulator.

Dependencies and integration role:
- The file depends on the TIC54X-specific GAS parser and encoder understanding this assembly syntax.
- By location under `gas/testsuite/gas/tic54x/`, this source is test input for the assembler testsuite, likely intended to detect missing opcode table entries, operand-class mismatches, or encoding regressions across addressing modes.

Risks and maintenance concerns:
- The file is intentionally repetitive and hand-expanded; that is good for coverage but makes review and manual edits error-prone.
- A silent typo in one operand form or address literal could create false negatives/positives in tests while being hard to spot.
- Because the chunk is dense and pattern-driven, any backend syntax change for one addressing family may require synchronized updates across many lines.

Study notes:
- Read this as a coverage matrix, not executable logic.
- The main thing to track is which operand dimensions are being crossed: addressing mode × immediate range × accumulator combination.
- This chunk especially stresses `ADD` acceptance for `AR5`-`AR7` indirect forms and modulo/indexed addressing, which are likely areas where assembler operand decoding is easy to regress.

### Chunk 4: `chunk-ae49a92af099-00004-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is a large operand-matrix test for the TI C54x GAS backend. It enumerates legal spellings of many instructions and addressing forms so the assembler can accept and encode each variant. The visible region starts mid-`ADD` coverage and continues through arithmetic/logical ops, branches/calls, bit operations, DSP/memory ops, far-control-flow forms, and dual-issue `LD || MAC` combinations.

Important visible structure and symbols:
- Family headers in comments document the intended mnemonic form and case count, e.g. `ADDsmem_I`, `ADDxmym`, `ANDM_I`, `BANZ`, `BC`, `CCD`, `DADD_I`, `FRAME`, `LDM_I`, `LDandMAC`.
- Trailing numeric comments (`; 1`, `; 240`, etc.) act as case indices, making omissions or reorderings detectable by humans during maintenance.
- Operand-space coverage is systematic across accumulators `A`/`B`, address registers `AR0`..`AR7`, direct memory `*(addr)`, indexed forms `*ARn(offset)`, pre/post increment and decrement, and modulo-addressing forms using `%`.
- Immediate and shift ranges are explicitly swept, especially `-16..15` and `0..15`.
- Control-flow conditions cover the C54x condition namespace such as `UNC`, `ALT`, `BLT`, `ANOV`, `BIO`, `TC`, `C`, plus ordered multi-condition combinations.
- Delayed control-flow opcodes (`BACCD`, `BANZD`, `BCD`, `CCD`, `CALLD`, `CALAD`, etc.) are followed by explicit `NOP` delay slots in-source.
- `.if $isdefed("__allow_far")` gates far-address instruction coverage (`FB`, `FBD`, `FCALL`, `FRET`, etc.), so this file adapts to assembler configuration.

Dependencies and integration role:
- Depends on the GNU assembler’s C54x parser and encoder understanding TI-style assembly syntax, pseudo-ops like `.if`/`.endif`, `$isdefed`, parallel instruction syntax (`LD ... || MAC ...`), and C54x-specific addressing modes.
- As a GAS testsuite source file, its role is regression coverage for opcode acceptance/encoding breadth rather than algorithmic behavior. The actual pass/fail oracle is not visible in this chunk, but the source is clearly designed to feed assembler test harnesses.

Notable risks in the visible code:
- The file is extremely repetitive and likely hand-generated or generator-derived; it is fragile to off-by-one omissions, duplicate cases, or comment/count drift.
- Some sections rely on instruction-specific constraints that are easy to break accidentally, e.g. delayed branches needing `NOP`s, `LDM_I` explicitly skipping modes `12-15` for MMR access, and write-operation sections explicitly including indirect mode 3.
- Conditional far-opcode coverage means failures may hide if `__allow_far` is not enabled in a given test configuration.
- Because this chunk is only source enumeration, semantic coverage depends on external expected-output files not shown here.

Study notes:
- Read the family headers as a compact grammar for each opcode’s operand classes; they are the fastest way to navigate the matrix.
- The chunk shows how C54x addressing modes are normalized across many mnemonics: plain indirect, auto-update, indexed, modulo, direct absolute, and paired X/Y memory forms.
- Branch/call sections are useful for understanding assembler syntax for delayed versus non-delayed flow control.
- `LDandMAC` is especially ABI/tooling-relevant because it exercises parallel-issue parsing, which is typically more error-prone than single-instruction forms.
- Comments like `Skipped Indirect Addressing Modes 12-15 due to MMR access` and `Included Indirect Addressing Mode 3 due to Write Operation` are key maintenance hints; they encode architectural exceptions directly in the test source.

### Chunk 5: `chunk-ae49a92af099-00005-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is an exhaustive assembler test matrix for TI C54x `LD`-family encodings and parallel forms. It is not algorithmic code; it is a data-like conformance corpus whose purpose is to force `gas` to accept and encode many operand/register/addressing combinations, especially for parallel execution syntax like `LD ... || MAC/MACR/MAS/MASR ...`.

Important visible structure and symbols:
- Section labels are comment-only descriptors with expected cardinalities, e.g. `LDandMACR`, `LDandMAS`, `LDandMASR`, `LDarp`, `LDasm`, `LDdp`, `LDdpk9`, `LDk8`, `LDlkShift`, `LDsdShift`, `LDsmemShift_I`.
- The numbered trailing comments (`; 1`, `; 1024`, etc.) act as a human audit trail to confirm full coverage of each operand Cartesian product.
- Registers and operands under test include accumulators `A`/`B`, auxiliary registers `AR0`..`AR7`, special registers `ARP`, `ASM`, `DP`, and addressing forms such as `*ARn`, post/pre increment-decrement variants, circular/banked `%` modes, indexed forms like `*AR0(02260h)`, `*+AR0(...)`, and absolute indirect `*(...)`.
- Immediate-width/range coverage is explicit: `K3` for `ARP`, `K5` for `ASM`, `K8` for `A/B`, `K9` for `DP`, and shift operands from `-16` to `15`.

Dependencies and integration role:
- This file depends on the TIC54x GAS parser/opcode table understanding the exact assembler syntax and operand legality for these mnemonics.
- In the testsuite, it likely pairs with expected assembly/disassembly or pass/fail harness files elsewhere, but those are not visible in this chunk.
- The chunk specifically stresses binary-tooling-relevant behavior: operand decoding, addressing-mode parsing, parallel-instruction formatting, and immediate-field width handling.

Risks and maintenance concerns:
- Coverage is intentionally huge and repetitive, which is good for backend validation but hard to review or edit safely by hand.
- A single typo in an operand form, count comment, or register permutation can silently reduce coverage unless another harness file checks emitted encodings.
- Because this is a partial view, some sections begin or end mid-matrix, so local numbering alone cannot prove whole-file completeness.
- The test is syntax-heavy rather than semantic; it verifies acceptance/encoding breadth more than runtime correctness.

Study notes:
- Treat this as a generated or generation-style matrix, even if stored as plain assembly.
- The most important concepts to extract are C54x parallel issue syntax `||`, the dense indirect addressing vocabulary, and how `LD` combines with MAC-family operations and shift/immediate variants.
- The comment headers give the intended operand model; reading one header plus a few dozen examples is more useful than line-by-line reading of the full matrix.

### Chunk 6: `chunk-ae49a92af099-00006-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s` (partial chunk)

Purpose: this chunk is an exhaustive assembler input matrix for the TI C54x GAS testsuite. It enumerates legal spellings of many instruction families, mainly `LD`, `LMS`, `LTD`, `MAC`, `MACA`, `MACAR`, `MACD`, `MACP`, `MACR`, and `MACSU`, across large combinations of addressing modes, destination registers, shift/immediate fields, and accumulator selections.

Important symbols/configuration:
- Address registers: `AR0` through `AR7`.
- Accumulators/registers: `A`, `B`, `T`, `TS`.
- Addressing forms repeatedly exercised: `*ARn`, `*ARn-`, `*ARn+`, `*ARn-0B`, `*ARn-0`, `*ARn+0`, `*ARn+0B`, `*ARn-%`, `*ARn-0%`, `*ARn+%`, `*ARn+0%`, `*ARn(offset)`, `*+ARn(offset)`, `*+ARn(offset)%`, and absolute `*(addr)`.
- Immediate/shift domains visible here:
  - signed shift/immediate ranges like `-16..15` for many `LD` forms,
  - shift counts `0..15` for `LD Xmem, SHFT, AB`,
  - program-memory addresses like `004D0h`,
  - sequential synthetic data addresses like `02AA0h`, `02B40h`, `02C60h`.
- Comment banners such as `; LDsmem_I : LD Smem_I, AB : 240` and `; MACRxmym : MACR Xmem, Ymem, AB, AB2 : 1536` document the intended opcode family and the number of enumerated cases.

Dependencies:
- Depends on the TIC54X GAS parser and opcode encoder accepting all of these operand forms and aliases.
- Depends on testsuite machinery treating this assembly file as a golden input corpus, though that harness is not shown in the chunk.
- Uses no macros or symbols in the visible region; all coverage is spelled out literally.

Integration role:
- This file acts as a backend coverage vector, not application logic.
- The chunk stresses operand decoding more than control flow: it validates that the assembler can parse and encode the full cross-product of memory modes, auxiliary register updates, signed small immediates, and accumulator-routing variants.
- The repeated family/count structure suggests the file is organized as a conformance catalog for opcode/addressing-mode coverage.

Risks:
- The file is highly repetitive and likely difficult to audit manually; omissions or duplicates are easy to miss.
- Because failures would appear as one bad line among thousands, debugging regressions from this file alone can be slow.
- Sequential hard-coded addresses may unintentionally encode assumptions about operand width/boundaries; changes in parser rules could create broad, noisy breakage.
- Since this is a partial chunk, local completeness of a family cannot be assumed even when the visible section looks exhaustive.

Study notes:
- The chunk starts midstream inside a dense `LD` matrix, then resets into named subfamilies with explicit case counts.
- `LD` coverage is especially broad: memory-to-accumulator, memory-to-`T`, memory-to-`TS` plus accumulator, and shifted `Xmem` loads.
- `LMS` and later `MACR`/`MACSU` sections test two-memory-operand forms and accumulator-routing variants, which are usually where backend operand-class bugs show up.
- The comments are valuable: they reveal the author’s intended combinatorial size, useful for spotting missing rows if the file is regenerated or edited.

### Chunk 7: `chunk-ae49a92af099-00007-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is an exhaustive assembler test matrix for TI C54x GAS opcode parsing/encoding, not application logic. It enumerates legal operand forms for large instruction families including `MACSU`, `MAC`, `MAR`, `MAS`, `MASA`, `MASR`, `MAX`, `MIN`, `MPY`, `MPYA`, `MPYR`, `MPYU`, `MVDD`, `MVDK`, plus immediate and dual-memory variants. The repeated section comments such as `; MACsmemlk_I : ... : 720` and trailing ordinal comments `; 1`, `; 2`, etc. act as embedded coverage metadata: they document the intended operand-space size and make omissions/duplications easier to spot.

Important symbols are the addressing-mode spellings and accumulator/register combinations the backend must accept. Visible operand classes include indirect AR registers (`*AR0`..`*AR7`), pre/post update forms (`-`, `+`, `+0%`, `-0`, `-0B`, `%` variants), indexed/displaced forms (`*ARn(addr)`, `*+ARn(addr)`, `*+ARn(addr)%`), absolute memory (`*(addr)`), immediates (`#0323Ch`), accumulators (`A`, `B`), and multi-accumulator result forms (`A, A`, `A, B`, `B, A`, `B, B`). Dual-memory families like `MACxmym`, `MASRxmym`, `MASxmym`, `MPYxmym`, and `MVDD` are especially important because they exercise cross-products of X-memory and Y-memory addressing modes, which is where parser/encoder bugs often hide.

Its integration role is to drive the C54x assembler frontend and instruction encoder through a very broad positive-coverage corpus. The file depends on GAS understanding C54x-specific syntax, operand classes, and opcode form resolution; the chunk is effectively a declarative spec of accepted spellings. Risks are mostly maintenance risks: this is highly repetitive, likely generator-produced or at least mechanically curated, so hand edits can silently break coverage counts or miss one permutation. It is also mainly positive testing in this view; invalid-form rejection is not visible here. Study this file by grouping lines by opcode family and then by operand-dimension axis: memory mode, immediate-vs-memory form, single-vs-dual accumulator result, and X/Y paired memory permutations.

### Chunk 8: `chunk-ae49a92af099-00008-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s` (chunk)

This chunk is a large opcode-coverage test matrix for the TI C54x GAS backend. It is not algorithmic code; it is declarative test input that enumerates legal instruction forms so the assembler can accept, parse, and encode them correctly across operand classes, addressing modes, delay slots, and optional ISA features.

Important visible structure and symbols:
- Family headers in comments document the operand schema and expected variant count, for example `; MVDP_I : MVDP Smem_I, Pmad : 120`.
- Addressing coverage is systematic across `AR0`..`AR7`, with forms like `*ARn`, post/pre increment-decrement forms, `%` variants, displacement forms like `*ARn(....h)`, `*+ARn(...)`, and absolute indirect `*(....h)`.
- Register and operand namespaces exercised here include accumulators `A`/`B`, stack pointer `SP`, memory-mapped registers `MMR`, auxiliary registers `AR0`..`AR7`, `ASM`, port addresses `PA`, and immediate literals with C54x-style hex syntax like `033F0h`.
- Delay-slot instructions are explicitly followed by `NOP` padding in-source: `RCD`, `RETD`, `RETED`, `RETFD`, `RPTBD`, `RPTZ`, and all `RPT` variants shown here.
- Optional ISA handling is visible via `.if $isdefed("__allow_lp") ... .endif`, which gates `RND`.
- Test-generation policy is partly encoded in comments, e.g. “Skipped Indirect Addressing Modes 12-15 due to MMR access” and “Included Indirect Addressing Mode 3 due to Write Operation.”

Instruction groups visible in this partial view:
- Move/data-transfer coverage: `MVDK`, `MVDM`, `MVDP`, `MVKD`, `MVMD`, `MVMM`, `MVPD`.
- ALU/bit/normalize ops: `NEG`, `NOP`, `NORM`, many `OR` forms, `ORM`, `RSBX`, `SSBX`.
- Stack, memory, and port I/O ops: `POPD`, `POPM`, `PSHD`, `PSHM`, `PORTR`, `PORTW`, `READA`.
- Control-flow and repeat ops: `RC`, `RCD`, `RET*`, `RPTB`, `RPTBD`, `RPTZ`, `RPT` with immediate and memory operands.
- DSP/math-heavy forms: `POLY`, `SQDST`, `SQURA`, `SQURS`, `SQUR`, `SACCD`, `SRCCD`, `SAT`, `SFTA`, `SFTC`, `SFTL`.
- A very large `STH` matrix dominates the end of the chunk, combining source accumulator, shift values from negative through positive ranges, and the full indirect addressing set, including write-only forms marked as intentionally included.

Dependencies and integration role:
- The file depends on GAS’s C54x target parser and encoder understanding this assembly syntax; the surrounding testsuite path indicates it is intended for automated assembler regression tests.
- Its integration role is binary-tooling validation: it stress-tests operand decoding, encoding selection, immediate-range handling, special-register syntax, condition-code parsing, and delay-slot rules for the target backend.

Risks and maintenance notes:
- This is highly brittle, manually enumerated coverage data. A typo in one operand, count comment, or immediate literal can silently reduce coverage or misdiagnose a backend regression.
- Commented counts are part of the maintainability contract; if edited, they can drift from the actual number of emitted variants.
- The “skip/include due to MMR access/write operation” comments are important semantic exceptions; changing backend legality rules without updating these matrices will create false failures or missed cases.
- Because this is a partial chunk, it starts mid-sequence and ends mid-`STH` matrix (`S` at the end), so local completeness cannot be assessed from the prompt alone.

Study notes:
- Read this as a generated or generation-like exhaustiveness table, not hand-written control flow.
- The most valuable patterns are the operand taxonomies: condition combinations for `RC`/`RCD`, shift ranges for `OR`/`SFTA`/`SFTL`, and the repeated indirect-addressing template reused across memory instructions.
- If researching backend behavior, these sections tell you which operand combinations the testsuite considers valid and which special cases require explicit exclusion.

### Chunk 9: `chunk-ae49a92af099-00009-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is a generated-looking opcode coverage matrix for TI C54x `gas`, not hand-written algorithmic code. Its purpose is to exhaustively enumerate valid encodings of store-family instructions across operand classes, shift/immediate variants, and indirect addressing modes so the assembler backend can be validated against a broad syntax/encoding surface.

Important visible symbols and operand spaces:
- Instructions covered here are mainly `STH`, `STLM`, and `STL`.
- Register-like operands include accumulators `A` and `B`, `ASM`, and MMR/immediate-style targets such as `44h`, `45h`, etc.
- Indirect address registers span `AR0` through `AR7`.
- Addressing forms are heavily cross-producted: `*ARn`, `*ARn-`, `*ARn+`, `*+ARn`, `*ARn-0B`, `*ARn-0`, `*ARn+0`, `*ARn+0B`, `*ARn-%`, `*ARn-0%`, `*ARn+%`, `*ARn+0%`, indexed forms like `*ARn(03F58h)`, pre-increment indexed forms like `*+ARn(03F59h)`, and absolute indirect `*(03F5Bh)`.
- Shift/immediate coverage is explicit for signed shift values from `-16` through `15`, e.g. `STH B, -16, *AR0` and `STL A, -16, 4Bh`.
- Comment banners define logical test groups and expected cardinalities, e.g. `STHsmem_I : ... : 256`, `STHxmShift : ... : 512`, `STLM_I : ... : 192`, `STLsmemShift_I : ... : 8448`.

Dependencies and integration role visible from the chunk:
- The file depends on the TI C54x assembler syntax accepted by GNU `gas`, especially parsing of accumulator operands, MMR names, indirect addressing modes, shift fields, and hex constants with `h` suffixes.
- The numbered end-of-line comments act as stable case indices for the testsuite, making it easier to correlate assembler failures with a specific operand combination.
- Group comments encode architectural constraints directly into the test source, such as “Included Indirect Addressing Mode 3 due to Write Operation” and “Skipped Indirect Addressing Modes 12-15 due to MMR access”; this makes the file part test vector set, part executable spec for legal operand combinations.

Risks and maintenance concerns:
- Because coverage is expressed as a huge explicit matrix rather than macros or generation code, it is brittle to manual edits: an omitted line, duplicated case number, or wrong absolute address can silently create gaps or make failures hard to audit.
- The file is only a partial semantic oracle. It verifies acceptance/encoding coverage, but from this chunk alone it does not show expected diagnostics or emitted bytes, so correctness still depends on companion tests elsewhere.
- The chunk starts mid-line (`TH A, 15, *AR3`), confirming this is only a partial view; conclusions should stay limited to store-op coverage patterns rather than the full file’s scope.

Study notes:
- Read the chunk by group banner, not line by line. Each banner defines a Cartesian product over source accumulator, shift range, and permitted addressing modes.
- The most useful patterns here are the architecture-specific exclusions/inclusions in comments; they reveal backend rules more clearly than the repeated opcode rows.
- `STH` covers half-word stores with rich shift/address combinations, `STLM` targets MMR/MMR-indirect forms with reduced legal addressing space, and `STL` expands into both `ASM`-qualified and generic `Smem`/`Smem_I` variants with very large shift-by-address matrices.

### Chunk 10: `chunk-ae49a92af099-00010-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is a large operand-matrix test for the TI C54x GAS backend. It enumerates legal spellings of store-family and parallel instructions, with line comments used as case indices and block comments naming the semantic bucket being covered, such as `STLsmem_I`, `STLxmShift`, `STM`, `STM_I`, `STRCD`, `STandADD`, `STandLD`, and `STandLDT`.

Important visible symbols and syntax:
- Registers and operands: accumulators `A`/`B`, `T`, auxiliary registers `AR0`..`AR7`, direct hex addresses like `*(0481Bh)`, and MMR targets like `0Ch`.
- Indirect-addressing forms are heavily exercised: `*ARn`, `*ARn-`, `*ARn+`, `*+ARn`, `*ARn-0B`, `*ARn+0B`, `*ARn-%`, `*ARn+0%`, `*ARn(offset)`.
- Instruction families covered here:
  - `STL` with shift/immediate operands and memory classes, including signed shifts `-16` through positive values and both accumulator sources.
  - `STM #imm, ...` for direct MMR and indirect MMR writes.
  - `STRCD Xmem, cond4` using condition mnemonics like `ALT`, `BLT`, `AEQ`, `BNEQ`.
  - Parallel issue forms like `ST ... || ADD ...`, `ST ... || LD ...`, and `ST ... || LD ..., T`.
- Comments encode configuration constraints visible in-source:
  - “Included Indirect Addressing Mode 3 due to Write Operation.”
  - “Skipped Indirect Addressing Modes 12-15 due to MMR access.”

Dependencies and integration role:
- Depends on the C54x assembler’s parser, operand classifier, addressing-mode validator, condition-code table, and encoder for parallel instructions.
- Serves as regression input for the GAS testsuite rather than executable program logic; its role is to prove the assembler accepts and encodes the full opcode/addressing cross-product for this target.

Risks in this chunk:
- The file is highly repetitive and likely machine-generated or mechanically expanded; accidental omissions/duplicates are hard to spot manually.
- Coverage comments like `: 256`, `: 512`, `: 1024` can drift from the actual enumerated cases if edits are made by hand.
- Special syntactic forms such as `%`, `+0%`, parallel `||`, and signed shift/immediate operands are parser-sensitive; small grammar regressions would likely surface here.
- MMR-specific exclusions are documented in comments only; if backend rules change, the matrix may become stale without obvious structural failure.

Study notes:
- The chunk shows a systematic pattern: vary source register/set, then sweep addressing forms, then sweep shift/immediate or paired opcodes.
- `STLsmem_I` and `STLxmShift` illustrate that write-capable operands permit a different subset of indirect modes than read-only categories.
- The parallel instruction blocks are especially useful for understanding operand-coupling rules on C54x: one store-side `Ymem` operand paired with one `Xmem` arithmetic/load operand, with accumulator destination alternatives (`A`, `B`, or `T`) expanded exhaustively.
- Because this is only a partial view, no test harness directives, expected diagnostics, or comparison files are visible here.

### Chunk 11: `chunk-ae49a92af099-00011-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is a mechanically enumerated assembler test corpus for TI C54x GAS opcode coverage. It does not implement program logic; instead it exhaustively lists legal instruction spellings and operand combinations so the assembler can parse and encode them. The visible region finishes one `ST B ... || LD ...` matrix, then expands large parallel-instruction families such as `ST AB, Ymem || MAC/MACR/MAS/MASR/MPY/SUB Xmem, AB`, each annotated with expected case counts like `1024`.

Important visible symbols and syntax are the accumulator/register operands `A`, `B`, `T`, `TRN`; address registers `AR0`..`AR7`; indirect addressing forms like `*ARn`, `*ARn-`, `*ARn+`, `*+ARn`, `*ARn-0B`, `*ARn+0%`, displacement/indexed forms like `*AR0(048C6h)`, `*+AR0(048C8h)`, and absolute indirect `*(048CCh)`. The `||` token marks parallel issue forms. Immediate operands use C54x-style hex literals such as `#048B9h`. Comment headers such as `; STlk_I : ST lk, Smem_I : 128` and numbered trailing comments document the intended Cartesian-product size and per-line ordinal, which is useful for spotting missing permutations.

Dependencies visible from the chunk are the TIC54x assembler parser/encoder and whatever testsuite machinery consumes this source file; the file’s role is to stress instruction selection, operand decoding, and addressing-mode acceptance for binary-tooling correctness. The main risks are maintenance and trustworthiness: this is a very large hand-expanded matrix, so omissions, duplicate rows, or mislabeled counts are easy to introduce and hard to review manually. Another risk is that these cases mostly validate syntax/encoding reachability; they do not by themselves show semantic execution correctness. Study notes: the chunk is organized by instruction family, usually as full cross-products over store destination form, source memory form, and destination accumulator; later sections switch to scalar store forms (`ST lk`, `ST T`, `ST TRN`) and then to `SUB ..., 16, ...` forms with both direct and extensive indirect-addressing coverage.

### Chunk 12: `chunk-ae49a92af099-00012-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is a dense opcode-coverage table for the TI C54x GAS backend. It is not algorithmic code; it is a handwritten assembly corpus whose purpose is to exercise parser and encoder acceptance across many legal operand combinations for subtract-family instructions. The visible portion covers late `SUB` variants, then `SUBB`, `SUBC`, `SUBS`, and large operand-matrix sections such as `SUBasm`, `SUBlkShift`, `SUBsdShift`, `SUBsmem`, `SUBsmemShift`, and especially the enormous `SUBsmemShift_I`.

Important visible symbols are the instruction families themselves plus the comment headers that define operand classes and expected cardinality, for example `; SUBB_I : SUBB Smem_I, AB : 240` or `; SUBsmemShift_I : SUB Smem_I, SHIFT, AB, AB2 : 23760`. Operand space is enumerated systematically across accumulators `A`/`B`, destination forms with optional second accumulator, literal shifts from `-16` through `15`, immediate literals like `#04B20h`, direct small-memory operands like `1Ch`, absolute memory forms like `*(04A42h)`, and indirect-addressing forms on `AR0`-`AR7` including postincrement, postdecrement, indexed, circular/qualified `%`, and displacement forms such as `*AR1+0B`, `*+AR0(04D12h)%`, and `*AR6-0%`. The trailing `; n` comments appear to number each case within a family, which helps correlate coverage counts with expected assembler output.

Dependencies visible in the chunk are purely syntactic and toolchain-facing: this source depends on the TIC54x GAS frontend understanding C54x-specific register names, addressing modes, literal syntax (`04A60h`, `#...h`), and operand-order rules for each mnemonic. Its integration role inside the testsuite is to act as exhaustive binary-tooling input: assemble-time acceptance and encoding of these lines are the behavior under test. No runtime behavior, control flow, symbols, or data layout are being defined here.

Risks are mainly maintenance and coverage integrity. The file is extremely repetitive and manually enumerated, so off-by-one mistakes in comments, skipped combinations, duplicated lines, or mnemonic/addressing mismatches are hard to spot by inspection. Because this chunk begins and ends mid-table, any consumer of the notes should remember that header-to-body completeness cannot be validated from the chunk alone. Study notes: treat the section headers as the semantic map, then read each block as a Cartesian product over addressing mode, shift/immediate range, source accumulator, and destination accumulator; the large `SUBsmemShift_I` block is the clearest example of that pattern.

### Chunk 13: `chunk-ae49a92af099-00013-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is a large operand-matrix for the `SUB` instruction in the TI C54x GAS testsuite. It enumerates many legal-looking assembly spellings rather than implementing program logic, covering combinations of indirect/register-relative/absolute memory operands, optional displacement-like values from `-16` through `15`, and accumulator selections involving `A` and `B`.

Important visible symbols and syntax:
- `SUB` is the only opcode in this chunk.
- Addressing forms vary heavily: `*ARn`, `*ARn-`, `*ARn+`, `*ARn-0B`, `*ARn+0B`, `*ARn-%`, `*ARn+%`, `*ARn(offset)`, `*+ARn(offset)`, `*(addr)`, and `%` suffixed variants.
- Registers covered here progress through `AR2`, `AR3`, `AR4`, and into `AR5`.
- Accumulator operands are exhaustively permuted: `A, A`, `A, B`, bare `A`, `B, A`, `B, B`, bare `B`.
- A signed small immediate-like field is swept across `-16..15` for most addressing forms.
- Trailing comments like `; 7305` appear to be monotonically increasing case IDs, useful for locating a failing encoding or parse case.

Dependencies and integration role:
- As a `.s` file under `gas/testsuite/gas/tic54x/`, this is assembler input for target-specific regression coverage.
- Its role is to stress parsing and encoding of `SUB` across C54x operand/addressing variants, especially edge-value immediates and punctuation-heavy address syntaxes.
- The value is breadth: a backend/parser change that mishandles one addressing spelling or operand ordering should fail on a narrow, identifiable case number.

Risks:
- The file is highly repetitive and likely generated or mechanically maintained; manual edits are likely to introduce omissions, duplicate cases, or misordered variants.
- Because many forms differ only by a character (`+`, `-`, `0`, `B`, `%`, parentheses), parser regressions can be subtle and easy to miss without this exhaustive matrix.
- If case numbers are referenced by external expectations or debugging workflow, renumbering or inserting rows can reduce traceability.

Study notes:
- Read this as a coverage table, not as algorithmic code.
- The key structure is the Cartesian product: addressing mode × immediate range × accumulator form.
- For backend work, these rows are useful exemplars of the accepted surface syntax for C54x `SUB`, especially uncommon variants like `%` suffixed indirect forms and parenthesized offsets.

### Chunk 14: `chunk-ae49a92af099-00014-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is a dense opcode-coverage table for TI C54x GAS tests, centered almost entirely on `SUB` instruction forms. It enumerates many legal operand combinations rather than implementing algorithmic logic: indirect-memory operands through `AR5`, `AR6`, and `AR7`; pre/post increment-decrement forms (`*ARx-`, `*ARx+`, `*ARx-0B`, `*ARx+0B`, `*ARx-%`, `*ARx+0%`, etc.); indexed/displacement forms (`*ARx(05xxxh)`, `*+ARx(05xxxh)`, `*(05D50h)`); optional `%` and `B` suffix variants; immediate second operands from `-16` through `15`; and accumulator destination/source combinations involving `A` and `B`. The leading semicolon numbers appear to be stable case IDs or sequence markers for the generated matrix.

Important visible symbols are the assembler mnemonics and operand syntax themselves rather than labels or macros. The key configuration encoded here is the operand-space coverage matrix: each addressing mode is exercised across accumulator variants (`A`, `B`, `A,A`, `A,B`, `B,A`, `B,B`) and immediate ranges. That makes this file highly dependent on the C54x GAS parser, operand validator, and instruction encoder accepting every spelled form exactly as written. In the testsuite, this source acts as a broad regression net for binary-tooling behavior: if operand parsing, addressing-mode classification, or opcode emission changes, assembly of this file should expose it quickly.

Risks in this chunk are mostly maintenance and coverage-quality risks. Because the file is highly repetitive and table-like, it is easy to introduce silent omissions, duplicated combinations, or malformed one-off entries that humans will miss in review. The chunk does not show expected-output files, so from this view alone you cannot confirm whether validation is “assemble succeeds”, exact encoding comparison, or both. Study notes: treat the file as generated or generation-like data; read it by operand families, not line by line. The visible structure is “hold mnemonic constant, sweep addressing mode, then sweep immediate range and accumulator permutations,” which is useful when auditing whether a parser/encoder change might break only one addressing family.

### Chunk 15: `chunk-ae49a92af099-00015-of-00015`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s` (chunk)

This chunk is the tail of an exhaustive TIC54x assembler test source. Its purpose is coverage, not algorithmic behavior: it enumerates legal operand forms for several instruction families so the assembler can accept, encode, and distinguish many syntax variants.

Important visible symbols and syntax:
- `testend:` is the terminal label; `B testend` creates a self-loop so the assembled program has a stable end point.
- `.end` terminates the assembly source.
- Comment banners such as `; SUBsmem_I : SUB Smem_I, AB : 240` act like in-file coverage metadata: they name a form and state the expected variant count.
- Operand vocabulary is broad and systematic:
  - accumulators `A`, `B`
  - auxiliary registers `AR0`..`AR7`
  - indirect modes like `*ARn`, `*ARn-`, `*ARn+`, `*ARn-0B`, `*ARn+0%`, `*+ARn(offset)%`, `*(addr)`
  - immediates `#...h`
  - shifts ranging from negative values through `15`
  - condition tokens for `XC`, including `UNC`, `ALT`, `BLT`, `ANOV`, `BIO`, `NBIO`, and multi-condition permutations

Instruction families covered here:
- `SUB` variants over shifted immediates, indirect source memory, `TS`, X-memory shift forms, and X/Y dual-memory forms.
- `TRAP 0..31`, showing full interrupt-vector/immediate range coverage.
- `WRITA` over direct and indirect memory forms.
- `XC` with `N1` values `1` and `2`, plus many condition orderings; this suggests the parser must accept equivalent multi-condition spellings, not just one canonical order.
- `XOR` and `XORM` families across immediate, shifted, accumulator, direct-memory, and indirect-memory forms.

Dependencies and integration role:
- The chunk depends on TIC54x GAS syntax and instruction semantics being implemented in the assembler backend.
- Numeric comments (`; 1`, `; 2`, etc.) and monotonically changing placeholder addresses/immediates look designed for deterministic coverage accounting and easier diffing of generated expected outputs.
- As part of a testsuite source, this file likely integrates with assembler-based regression checks rather than runtime validation; the visible code itself does not assert results, it asserts encodability and syntax acceptance.

Risks:
- The file is highly repetitive, so manual maintenance is error-prone: easy to skip a case, duplicate one, or break count comments.
- Because this is only a source enumerator, semantic correctness of emitted opcodes is not visible in the chunk; any oracle must live elsewhere.
- Multi-condition `XC` permutations are especially fragile if parser rules or canonicalization change.
- Placeholder addresses like `064xxh` are systematic but opaque; they help uniqueness, not readability.

Study notes:
- Read the file as a grammar coverage matrix: each banner defines a production family, and the following block expands all operand combinations.
- The last visible lines confirm this is the end of the full-opcode sweep: `testend:` plus self-branch and `.end`.
- For understanding TIC54x addressing syntax, the `SUB ..._I`, `WRITA_I`, and `XOR ..._I` blocks are the densest reference material in this chunk.
