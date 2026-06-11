## `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s` (chunk)

This chunk is an operand-coverage block for Meta DSP shift instructions in the GAS testsuite. It systematically enumerates `LSLS`, `LSRS`, `ASLS`, and `ASRS` across many encoding prefixes (`D`, `DL`, `DR`, `DG`, `DB`, `DLR`, `DLG`, `DLB`, `DT`, `DBT`, `DGT`, `DRT`, `DLRT`, `DGWT`, etc.), operand classes, addressing modes, and some condition-code forms. The apparent purpose is assembler acceptance and encoding regression coverage rather than algorithmic behavior.

Important visible symbols/configuration:
- Shift mnemonics: `LSLS`, `LSRS`, `ASLS`, `ASRS`.
- Immediate shift ranges explicitly exercised: `#0xf`, `#0x10`, `#0x1f`.
- Register/accumulator operands: `D0Re0`, `D0.7`, `D1Re0`, `D1.7`, `AC0.0`, `AC1.0`.
- Memory/addressing forms: `[D0AR.0]`, `[D0AR.0++]`, `[D0AR.0+D0ARI.0++]`, `[D1BR.1]`, `[D1BR.1++]`, `[D1BR.1+D1BRI.1++]`, `[D0AW.0]`, `[D0AW.0++]`, `[D0AW.0+D0AWI.0++]`, `[D1BW.1]`, `[D1BW.1++]`, `[D1BW.1+D1BWI.1++]`.
- Other address expressions used to probe parser/ABI naming: `[A1LbP+A1LbP++]`, `[A1LbP+A1.7++]`, `[A1LbP+A1.8++]`, `[A0FrP+A0FrP++]`, `[A0FrP+A0.7++]`, `[A0FrP+A0.8++]`.
- Transfer/test operands and specials: `T5`, `PC`, `PCX`, `RA`, `TXSTAT`, `TXENABLE`, `TXMASKI`, `TXGPIOO`, `TXIDLECYC`, `RAM8X32`, `RAM8X`, `RABZ`, `RAWX`, `RAMX`.
- Conditional/qualified spellings appear inline: `ASRSNV`, `LSLSNV`, `DLNE ASLSNE`, `DHNE ASLSPL`, `DHCS ASLSVS`, `DECS LSRSLE`, `DLLS ASLSLS`.

Dependencies and integration role:
- Depends on Meta/MetaDSP GAS parser support for all shown register names, accumulator names, special registers, prefix qualifiers, and post-increment/indexed addressing syntaxes.
- Integrates with binutils GAS tests by acting as a “can this source assemble correctly?” corpus for dense encoding-space coverage.
- The chunk likely works with expected object/disassembly baselines elsewhere in the testsuite, but those files are not visible here.

Risks and maintenance concerns:
- Extremely repetitive; accidental duplication or omission is hard to spot manually.
- Coverage is syntax-heavy and not self-describing, so future ISA/parser changes could silently invalidate subsets without easy diagnosis.
- Because many cases differ by one token only, formatter/editor mistakes or whitespace drift could introduce misleading failures.
- The chunk mixes plain, conditional, and special-register forms in one stream, which increases the chance of parser ambiguity regressions but also makes targeted debugging harder.

Study notes:
- Read this as a Cartesian-product test matrix: prefix family × shift op × operand shape × addressing mode × immediate/special-register variant.
- The `D0*` and `D1*` sections mirror each other, suggesting parallel coverage for two register banks or operand namespaces.
- The later portion broadens from normal data/address operands into special-register aliases and conditional encodings, which is useful for understanding which non-general-purpose symbols GAS accepts in shift positions.
- If researching failures, cluster lines by prefix (`DB*`, `DG*`, `DLR*`, `DT*`) and by addressing mode rather than reading sequentially.
