## `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s` (chunk)

This chunk is a dense assembler test corpus for Meta DSP/Meta-specific GAS parsing and encoding. It is almost entirely a matrix of instruction forms rather than program logic: the file enumerates valid spellings for many opcode families, operand classes, modifier prefixes, addressing modes, and immediate edge values so the assembler backend can be regression-tested against broad ISA coverage.

Important visible symbol families are architectural operand names and opcode modifiers, not labels or control flow. The chunk heavily exercises:
- Shift/bit ops: `LSLS`, `ASLS`, `LSRS`, `ASRS`, `FFB`, `ABS`, `NORM`, `CMP`, `MIN`, `MAX`, `NMIN`, `TST`.
- Multiply variants: a very large `MUL` matrix with prefixes such as `D`, `DL`, `DU`, `DM`, `DUM`, `DLUM`, plus suffixed forms like `...WT`, `...ZT`, `...NT`, `...PT`.
- Data movement and special ops: `MOV`, `GETD`, `SETD`, `GETL`, `SETL`, `RTDW`, `RTDSW`, `XSDW`, `XSDB`, `XSDSB`, `XSDSW`, `MMOVD`, `MMOVL`.
- Special immediate/config-style forms: `T0`, `TF`, `T7` with packed immediate fields.
- Boundary immediates: `#0xf`, `#0x10`, `#0x1f`, `#0x7fff`, `#-0x8000`, `#-0x1`, suggesting explicit coverage of encoding limits and sign handling.

The operand space is intentionally systematic. Visible register/address classes include data registers like `D0Re0`, `D0.7`, `D1Re0`, `D1.7`; accumulators like `AC0.0`, `AC1.0`; address/pointer registers like `A0FrP`, `A1LbP`, `A0.7`, `A1.8`; and memory/address forms such as `[D0AR.0]`, `[D0AR.0++]`, `[D0AR.0+D0ARI.0++]`, `[D1BR.1]`, `[D1BR.1++]`, `[D1BR.1+D1BRI.1++]`, plus mixed address expressions like `[A0FrP+A0.7++]`. The recurring prefixes (`D`, `DL`, `DH`, `DB`, `DW`, etc.) appear to encode execution width, lane, or mode distinctions, and the test matrix varies them aggressively across the same base opcode.

Dependencies are implicit: this source depends on the Meta GAS frontend/parser, the Meta opcode table/encoder, and the testsuite harness that assembles this file. No macros, includes, labels, or inline directives are visible in this chunk; its value comes from raw source-form coverage. Integration-wise, this is a backend conformance asset: changes in operand grammar, register-class validation, immediate-range checks, or encoding tables would show up here as assembly accept/reject regressions.

Main risks are maintainability and blind spots. The chunk is extremely repetitive and manually enumerated, so omissions, accidental duplicates, or near-duplicate typos would be hard to detect by inspection. Coverage is wide but mostly positive; this slice does not show explicit negative tests for illegal forms. Because semantics are not exercised here, only source acceptance/encoding paths are visible; runtime correctness is outside the scope of this file.

Study notes:
- Read it as an encoding matrix, not executable code.
- Group lines by opcode family first, then by operand pattern, then by modifier prefix.
- The most informative patterns are the boundary immediates and the repeated addressing-mode sweeps; those likely correspond to assembler edge cases.
- `GETD`/`SETD`/`GETL`/`SETL` and `MMOVD`/`MMOVL` near the end look like specialized ABI/toolchain-relevant moves because they stress packed registers, tuple operands, and structured memory forms.
- If researching assembler behavior, this chunk is most useful for discovering accepted surface syntax and operand-class combinations for the Meta DSP ISA.
