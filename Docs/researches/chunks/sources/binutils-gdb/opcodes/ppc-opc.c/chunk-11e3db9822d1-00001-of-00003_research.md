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
