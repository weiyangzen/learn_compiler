## `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s`

This chunk is a dense assembler test matrix for MetaG DSP/dual-issue shift instructions. It is not algorithmic code; its purpose is to enumerate legal-looking instruction spellings and operand combinations so `gas` can parse, encode, and later compare output for a large cross-product of MetaDSP21 forms.

Important visible symbols and configuration:
- Shift op families dominate: `LSL`, `LSR`, `ASL`, `ASR`, plus suffixed forms such as `LSLS`, `LSRS`, `ASLS`, `ASRS`.
- Opcode prefixes/scheduling variants are heavily exercised: `D`, `DB`, `DL`, `DR`, `DG`, `DLB`, `DLR`, `DLG`, `DT`, `DLT`, `DWT`, `DLWT`, `DGT`, `DLGT`, `DGWT`, `DLGWT`, `DBT`, `DLBT`, `DBWT`, `DLBWT`, `DRT`, `DLRT`.
- Operand classes visible in the matrix:
  - Data regs: `D0Re0`, `D1Re0`, `D0.7`, `D1.7`, `D0.16`, `D1.16`
  - Accumulators: `AC0.0`, `AC1.0`
  - Address/pointer regs and frame/local-base aliases: `A0FrP`, `A1LbP`, `A0.7`, `A0.8`, `A1.7`, `A1.8`
  - Special/system names: `TTEXEC`, `TXENABLE`, `TXSTAT`, `TXMASKI`, `TXGPIOO`, `TXIDLECYC`, `PC`, `PCX`, `RA`, `RAM8X32`, `RAM8X`, `RABZ`, `RAWX`, `RAMX`
  - Literal shift counts: `#0xf`, `#0x10`, `#0x1f`
  - Memory forms: `[D0AR.0]`, `[D0AR.0++]`, `[D0AR.0+D0ARI.0++]`, `[D1BR.1]`, `[D1BR.1++]`, `[D1BR.1+D1BRI.1++]`, `[D0AW.0]`, `[D0AW.0++]`, `[D0AW.0+D0AWI.0++]`, `[D1BW.1]`, `[D1BW.1++]`, `[D1BW.1+D1BWI.1++]`
  - Trailing paired operands/testing resources: `T5`, bracketed `A0FrP`/`A1LbP` address expressions.
- Condition/predicate spellings are also under test: `NE`, `NV`, `LE`, `PL`, `LS` embedded in mnemonics like `DLNE ASLNE`, `DECS LSRLE`, `DLLS LSLLS`, `DHNE ASRPL`.

Dependencies and integration role:
- This file depends on MetaG target support in GNU `gas`: register tables, operand classifiers, parser grammar, condition-code parsing, and instruction encoder logic.
- The test likely integrates with the GAS testsuite harness by assembling this source and checking that all listed instruction variants are accepted and encoded consistently.
- The chunk specifically stresses operand-decoding boundaries across register, accumulator, immediate, memory, and special-register operands, as well as combined transfer/shift forms with `T5` and complex address-update syntax.

Risks visible from the chunk:
- Coverage is broad but brittle: because the file is essentially a giant cartesian product, small ISA grammar changes can cause large cascades of failures.
- Readability is very low; maintaining or auditing exact intended legality of each line is difficult without target documentation or expected-output files.
- The mix of ordinary registers and special names like `PC`, `RA`, `TX*`, `RAM*` suggests edge-case coverage where parser ambiguities are likely; these are precisely the places encoder regressions can hide.
- Immediate edge values `0xf`, `0x10`, and `0x1f` look intentional boundary tests for shift-width encoding and should be preserved carefully.

Study notes:
- Treat this as a specification-by-examples corpus for MetaG shift/transfer syntax rather than functional assembly.
- The visible organization is by operand mode families: pure register shifts, memory-source/destination shifts, accumulator-based forms, transfer-with-`T5` forms, then immediate-shift boundary cases.
- When researching failures, cluster by mnemonic prefix and addressing mode rather than by line number; adjacent lines usually vary only one operand dimension.
- If a parser or encoder bug appears, use these repeated matrices to isolate whether the break is tied to:
  - a specific shift op (`LSL` vs `ASR`)
  - an addressing update form (`[reg]` vs `[reg++]` vs indexed-postinc)
  - accumulator vs data-register operand class
  - conditional/suffixed opcode spellings
  - paired transfer syntax involving `T5` and bracketed address operands.
