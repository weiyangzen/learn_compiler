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
