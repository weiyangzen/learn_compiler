## `sources/binutils-gdb/opcodes/ppc-opc.c`

This chunk is the middle/later body of the PowerPC opcode database. It is almost entirely static `struct powerpc_opcode` table data: mnemonic strings mapped to encoding macros, decode masks, ISA/CPU feature gates, exclusion flags, and operand descriptor lists. The visible region covers a very broad slice of the ISA: conditional branch aliases (`b*ctr`, `b*tar`, `bcctr`, `bctar`), rotate/mask/immediate forms, scalar integer ops, special-register moves, load/store forms, VSX/VMX/vector ops, decimal floating-point, POWER8/9/10 additions, prefixed instructions, VLE instructions, LSP, and the start of SPE2.

Important visible symbols/configuration:
- `powerpc_opcodes[]` is the main table; `powerpc_num_opcodes = ARRAY_SIZE(powerpc_opcodes)` exposes its size.
- `prefix_opcodes[]` is explicitly documented as the table for 8-byte prefixed instructions; `prefix_num_opcodes` is its count.
- `vle_opcodes[]` is the Variable Length Encoding table for compressed/VLE forms; `vle_num_opcodes` is its count.
- `lsp_opcodes[]` and `spe2_opcodes[]` add extension-specific instruction sets.
- Entry shape is consistent: `{ "mnemonic", ENCODING_MACRO(...), MASK, ISA_FLAGS, EXCLUDE_FLAGS, { OPERANDS... } }`.
- Encoding helpers and masks visible here include families like `XLOCB`, `XLO`, `XLLK`, `XO`, `XRC`, `XX2`, `XX3`, `XX4`, `XSPR`, `DSO`, `DQX`, `PMLS`, `P8LS`, `PMMIRR`, `BD24`, `SCI8`, `SE_RR`, `VX`, plus masks such as `X_MASK`, `XO_MASK`, `XX1_MASK`, `P_D_MASK`, `C_MASK`.
- ISA/feature gating is data-driven through flags like `PPCVLE`, `EXT`, `POWER8`, `POWER9`, `POWER10`, `FUTURE`, `PPC64`, `PPCVSX3`, `PPCVSXF`, `PPCLSP`, `PPCSPE2`.
- Operand descriptors encode assembler/disassembler behavior, e.g. `RA`, `RS`, `RB`, `RT`, `BI`, `BH`, `CR`, `BF`, `D34`, `SI34`, `IMM32`, `ACC`, `DMR`, `XA6a`, `XB6a`.

Dependencies/integration role:
- This file depends heavily on macro definitions, operand enums, ISA flag bits, and `struct powerpc_opcode` declarations defined elsewhere in the opcodes subsystem.
- The comments make the integration role explicit: these tables drive assembler hash-table population and disassembler lookup, with separate tables for main, prefixed, VLE, and extension encodings.
- Multiple aliases share encodings but differ by feature bits or operand presentation, so table ordering and masks are part of semantic resolution.
- The prefixed table shows how POWER10 adds PC-relative and matrix/vector-prefixed forms (`pli`, `pla`, `plwz`, `plxv`, `pmxvf32ger*`, etc.), while the VLE table mirrors the same overall schema for compressed encodings.

Risks and maintenance concerns:
- Alias density is very high. Many mnemonics intentionally overlap encodings (`mr`/`or`, `not`/`nor`, `cmp*`, `bcctr`/`bcc`, `bso*`/`bun*`), so small ordering or mask mistakes can silently change printed mnemonics or accepted syntax.
- Feature gating is complex and easy to misapply: some instructions are `POWER10`, some `FUTURE`, some `PPCVLE|EXT`, and some use exclusion fields to hide/override variants.
- Operand descriptor accuracy is critical; the same encoding often appears with different operand views for alias mnemonics.
- Prefix and VLE tables are separate from the main table; adding a new instruction in the wrong table would break decode/encode coverage for that encoding class.
- This chunk is partial: it begins mid-entry and ends mid-`spe2_opcodes[]`, so full local invariants (ordering comments, helper definitions, surrounding table boundaries) are not visible here.

Study notes:
- Read this file as declarative ISA metadata, not algorithmic code.
- Group entries by encoding family and ISA generation rather than by raw file order; that makes the repetition manageable.
- Pay attention to suffix conventions in the data: `.` variants, link/non-link branch forms, `-`/`+` branch-prediction aliases, and `EXT`-marked synthetic/alias mnemonics.
- The most structurally important additions in this chunk are the separate `prefix_opcodes[]` and `vle_opcodes[]` tables; they show how the same backend supports multiple PowerPC encoding regimes with one common opcode record format.
