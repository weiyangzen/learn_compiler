# Research: sources/binutils-gdb/opcodes/ppc-opc.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/ppc-opc.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/ppc-opc.c/chunk-11e3db9822d1-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/ppc-opc.c/chunk-11e3db9822d1-00002-of-00003_research.md` |
| 3 | 524288-570000 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/ppc-opc.c/chunk-11e3db9822d1-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-11e3db9822d1-00001-of-00003`

## `sources/binutils-gdb/opcodes/ppc-opc.c`

**Purpose**

This chunk is the front half of the PowerPC opcode metadata source for GNU `opcodes`. It defines how nontrivial operands are encoded/decoded, builds the `powerpc_operands[]` descriptor table, declares a large macro layer for constructing opcode/mask constants, and begins `powerpc_opcodes[]`, the instruction table used by assembler/disassembler logic. The file is explicitly table-driven: instruction semantics are mostly represented as constant data plus small operand helper functions.

**Important symbols and configuration**

- `insert_*` / `extract_*` helpers are the core ABI-facing encoding rules for irregular operands.
  - Register remaps: `insert_arx/ary/rx/ry`, `extract_*` for 16-bit compressed/VLE-style GPR encodings.
  - Cross-field consistency encoders: `insert_bab`, `insert_btab`, `insert_rsb`, `insert_xab6`.
  - Branch hint / BO logic: `valid_bo_pre_v2`, `valid_bo_post_v2`, `valid_bo`, `insert_bo`, `insert_boe`, `extract_bom/bop/bdm/bdp`.
  - Prefix-immediate handling: `insert_d34`, `insert_si32`, `insert_pcrel`, `extract_pcrel1`.
  - Disassembly-suppression helpers: `extract_nsi34`, `extract_nsi32`, `extract_nsi`, `extract_mbe`, `extract_vlensi` deliberately set `*invalid = 1` so canonical mnemonics win.
  - Operand legality checks encode ISA rules directly: `insert_ls`, `insert_esync`, `insert_fxm`, `insert_sr`, `insert_bl`, `insert_xa6a`, `insert_xb6a`.
- `ISA_V2` and many `PPC_OPCODE_*` aliases drive dialect-sensitive behavior, especially branch hint encoding and instruction availability.
- `powerpc_operands[]` is the central operand schema:
  - Each entry is `{ bitm, shift, insert, extract, flags }`.
  - Many operands are aliases over the same slot (`RA`, `RA0`, `PRA0`, `RAQ`, etc.) with different flags or helpers.
  - `PPC_OPERAND_OPTIONAL`, `PPC_OPERAND_SIGNED`, `PPC_OPERAND_PARENS`, `PPC_OPERAND_GPR_0`, `PPC_OPERAND_NEXT`, `PPC_OPERAND_VSR`, `PPC_OPERAND_ACC`, etc. capture formatting/semantic rules.
- Opcode-construction macros (`OP`, `B`, `X`, `VX`, `XX2`, `XX3`, `P8LS`, `P_GER_MASK`, etc.) compress instruction-table entries into readable forms and define masks for matching/disassembly.
- Dialect aliases (`POWER8`, `POWER10`, `PPCSPE2`, `PPCVLE`, `SVP64`, `EXT`, etc.) are used to keep the opcode table compact.
- `powerpc_opcodes[]` starts here and is explicitly order-sensitive: the disassembler uses the first matching row.

**Dependencies**

- Includes: `sysdep.h`, `<stdio.h>`, `opcode/ppc.h`, `opintl.h`, `libiberty.h`.
- The file depends heavily on declarations from `opcode/ppc.h`:
  - `struct powerpc_operand`, `struct powerpc_opcode`
  - operand flag constants
  - CPU/dialect bitmasks and `ppc_cpu_t`
  - likely shared field/mask macros referenced here
- `_()` from `opintl.h` is used for localized operand-validation error strings.
- `ARRAY_SIZE` is used for `num_powerpc_operands`.

**Integration role**

- This file is the canonical shared definition layer between the PowerPC assembler and disassembler.
- Assemblers call `insert_*` through operand descriptors to validate operands and splice bits into instruction words.
- Disassemblers call `extract_*` and use opcode/mask ordering to decide which mnemonic to print; many helpers enforce canonical pretty-printing by invalidating alternative encodings.
- The prefix-form, MMA, SHA, VSX, VLE, SPE/SPE2, APU, and classic PPC instruction families all route through the same tables, so this file is a single compatibility choke point for ISA growth.

**Visible opcode-table coverage in this chunk**

- The opcode table begins with:
  - trap immediates (`tdi`, `twi` and many extended mnemonics)
  - large `OP=4` families: Paired Singles, Altivec/VSX, Power10 vector ops, SPE/SPE2, EFS/EFS2, APU/FSL/UDI forms
  - basic integer immediates (`mulli`, `subfic`, `addi`, `addis`, comparisons)
  - major branch families under opcodes `16`, `18`, `19`, including extensive extended mnemonic expansion for BO/BI/CR variants and link/absolute/hint forms
- Comments confirm the table is sorted by major opcode, with specificity ordering important for disassembly.

**Risks**

- Table-order fragility is high: adding a more general opcode before a more specific alias will silently change disassembly output.
- Hidden `*invalid < 0` convention for missing optional operands is non-obvious but relied on in several extractors (`extract_pcrel`, `extract_fxm`, `extract_ls`, `extract_pl`, `extract_tbr`, `extract_sxl`, etc.).
- Many helpers encode cross-field constraints by reading bits already present in `insn`; caller ordering matters if operand insertion sequence changes.
- Canonicalization-via-invalidation is subtle: some forms assemble but are intentionally never disassembled back to the same mnemonic.
- ISA-version branching is dense and easy to regress, especially BO hint rules across pre-v2 vs Power4+/`ISA_V2`.
- There is a duplicate `#define XWC_MASK ...` in the visible macro block; identical redefinition is likely harmless but is a maintainability smell.

**Study notes**

- Read this file as a declarative ISA database, not ordinary procedural code.
- The fastest way to understand a mnemonic is:
  1. find its opcode-table row,
  2. inspect its operand IDs in `powerpc_operands[]`,
  3. inspect any custom `insert_*`/`extract_*` hooks those operand IDs use.
- Pay special attention to operand families that intentionally collapse multiple hardware encodings into one printed mnemonic.
- Prefix instruction support is already visible here (`P8LS`, `P8RR`, `PMLS`, `PMRR`, `PCREL`, `D34`, `SI34`, `SI32`), so newer Power ISA work is not isolated elsewhere.
- This is only chunk 1/3: the visible `powerpc_opcodes[]` table is truncated mid-entry, so conclusions should be limited to the helper layer, operand table, macro layer, and the early opcode-table slice shown.

### Chunk 2: `chunk-11e3db9822d1-00002-of-00003`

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

### Chunk 3: `chunk-11e3db9822d1-00003-of-00003`

## `sources/binutils-gdb/opcodes/ppc-opc.c`

This chunk is the tail of the PowerPC SPE2 opcode definition table: a dense, table-driven mapping from mnemonic strings to binary encodings, masks, CPU feature gating, and operand layouts. It ends with `spe2_num_opcodes = ARRAY_SIZE (spe2_opcodes);`, so this table is meant to be iterated by generic assembler/disassembler logic rather than hard-coded per instruction.

Important visible symbols and configuration:
- Encoding builders: `VX(...)`, `VX_RB_CONST(...)`, `VX_SPE_CRFD(...)`, `VX_SPE2_HH(...)`, `VX_SPE2_SPLATB(...)`, `VX_SPE2_DDHH(...)`, `VX_SPE2_CLR(...)`, `VX_SPE2_OCTET(...)`, `VX_OFF_SPE2_MASK`, `VX_SPE2_EVMAR(...)`.
- Match masks: `VX_MASK`, `VX_RB_CONST_MASK`, `VX_SPE_CRFD_MASK`, `VX_SPE2_HH_MASK`, `VX_SPE2_SPLATB_MASK`, `VX_SPE2_DDHH_MASK`, `VX_SPE2_CLR_MASK`, `VX_SPE2_OCTET_MASK`.
- ISA/feature gate: every entry is tagged `PPCSPE2`, so these mnemonics are only valid when SPE2 support is enabled.
- Operand descriptors: register fields like `RD`, `RA`, `RB`, `RS`, condition-register field `CRFD`, and many specialized immediate forms such as `UIMM`, `SIMM`, `EVUIMM`, `EVUIMM_LT8`, `EVUIMM_LT16`, `EVUIMM_1/_2/_4/_8`, `..._EX0`, plus subword selectors like `DDD`, `BBB`, `HH`, `DD`, `MMMM`, `NNN`.

Visible instruction families:
- Dot-product / accumulate families: many `evdotp*`.
- Unary/vector transforms: `evabs*`, `evneg*`, `evext*`, `evrnd*`, `evcnt*`, `evpopcntb`.
- Unpack/saturate/min-max: `evunpk*`, `evsat*`, `evmax*`, `evmin*`.
- Shift/rotate/splat/permutation/select: `evsl*`, `evsr*`, `evrl*`, `evsplat*`, `evperm*`, `evswap*`, `evselbit*`.
- Loads/stores with splat and endian/offset variants: `evldb*`, `evldd*`, `evstd*`, `evstw*`, `evsth*`, etc.
- Multiply/add/sub/div and fused variants: `evmh*`, `evmb*`, `evmw*`, `evadd*`, `evsubf*`, `evdiv*`.
- Compare/set and reduction-style ops: `evcmp*`, `evset*`, `evsum*`, `evsad*`, `evabsdif*`.
- Pack/interleave/merge: `evpk*`, `evilv*`, `evdlv*`.
- Final count symbol: `spe2_num_opcodes`.

Dependencies and integration role:
- This code depends on macro definitions and operand enum definitions that are not shown here; those macros clearly encode bitfields and operand extraction/printing rules.
- The table is ABI/tooling-relevant because it defines what mnemonics the assembler accepts, what encodings it emits, and how the disassembler prints SPE2 instructions.
- The specialized operand forms imply tight coupling to parser/formatter code elsewhere that knows immediate range rules and odd SPE2 field layouts.

Risks and study notes:
- The table is very large and manually curated, so alias/duplication mistakes are a real maintenance risk.
- Visible same-encoding duplicates deserve scrutiny, for example opcode slot `VX (4, 461)` appears as both `evdotpwssmi` and `evdotpwsssi`, and `VX (4, 493)` appears as both `evdotpwssmia` and `evdotpwsssia`. These may be intentional aliases, but this chunk alone cannot prove that.
- Mnemonics with trailing `.` such as `evseteqb.` likely model record-setting variants via distinct opcode entries rather than a generic suffix rule.
- Many families differ only by suffixes encoding signedness, accumulation, saturation, lane width, or addressing mode; when studying this file, it is useful to group by macro shape and operand schema, not by mnemonic alphabetically.
