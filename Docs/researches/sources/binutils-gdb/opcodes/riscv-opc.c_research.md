# Research: sources/binutils-gdb/opcodes/riscv-opc.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/riscv-opc.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/riscv-opc.c/chunk-07d54a945142-00001-of-00002_research.md` |
| 2 | 262144-344745 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/riscv-opc.c/chunk-07d54a945142-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-07d54a945142-00001-of-00002`

## `sources/binutils-gdb/opcodes/riscv-opc.c`

Partial-view notes for the first half of the file.

- **Purpose:** This file is the RISC-V opcode database for the GNU opcodes library. In the visible chunk it does three jobs: defines canonical register/formatting tables, provides small predicate helpers for legality/alias matching, and populates the large `riscv_opcodes[]` table that maps mnemonics to encoding/mask/match metadata.

- **Important symbols and configuration:**
  - Name/format tables: `riscv_gpr_names_numeric`, `riscv_gpr_names_abi`, `riscv_fpr_names_numeric`, `riscv_fpr_names_abi`, `riscv_vecr_names_numeric`, `riscv_vecm_names_numeric`.
  - Formatting/semantic lookup tables: `riscv_rm`, `riscv_pred_succ`, `riscv_vsew`, `riscv_vlmul`, `riscv_vta`, `riscv_vma`, `riscv_th_vlen`, `riscv_th_vediv`, `riscv_fli_symval`, `riscv_fli_numval`.
  - Stack helper: `riscv_get_sp_base(insn_t opcode, unsigned int xlen)` computes aligned stack adjustment for Zcmp-style register-list encodings using `EXTRACT_BITS`, `OP_MASK_REG_LIST`, and `ZCMP_SP_ALIGNMENT`.
  - Matching helpers: `match_opcode` is the base predicate; specialized helpers enforce extra semantic restrictions such as register equality/inequality, even-register constraints, nonzero destinations, compressed-instruction hint rules, vector register equality, and vendor-specific restrictions (`match_th_load_inc`, `match_th_load_pair`, `match_cm_jt`, `match_cm_jalt`).
  - Bit-mask macros near the top (`MASK_RS1`, `MASK_RD`, `MASK_RM`, `MASK_VS1`, etc.) are local shorthands built from header-defined field positions and encoding macros.

- **Dependencies visible here:**
  - Heavy dependence on `opcode/riscv.h` for `struct riscv_opcode`, `insn_t`, `MATCH_*`, `MASK_*`, `INSN_CLASS_*`, operand extract/encode macros, and `INSN_*` flags.
  - `sysdep.h` is standard binutils portability scaffolding.
  - `stdio.h` is included, but not used in the visible chunk.
  - The opcode table relies on operand-string mini-DSLs such as `"d,s,t"`, `"o(s)"`, `"Vd,Vt,VsVm"`, `"WcI"`; parsing of those strings is elsewhere.

- **Integration role:**
  - `riscv_opcodes[]` is the central declarative interface between textual mnemonics and machine encodings for assembler/disassembler logic.
  - Each row binds mnemonic, XLEN constraint, ISA/extension class, operand format string, match value, mask, optional custom matcher, and behavior flags such as `INSN_ALIAS`, `INSN_MACRO`, `INSN_DREF`, branch/call markers, and byte-width markers.
  - The visible portion covers a very broad surface: base integer ISA, compressed aliases, atomics, FP (`H/F/D/Q`), vector ISA, crypto/bitmanip extensions, supervisor/hypervisor ops, and large vendor-specific spaces (CORE-V and T-Head).

- **Notable design details:**
  - The file is explicitly order-sensitive: overloaded instructions and register-vs-immediate ambiguities must stay contiguous and correctly ordered for lookup to choose the right form.
  - Many compressed forms are encoded as aliases of base instructions with stricter match predicates to suppress illegal or undesirable hint encodings.
  - Vendor extensions are integrated in the same table, not segregated by backend, so extension-class guards are essential for correctness.
  - Macros flagged with `INSN_MACRO` are not literal encodings; they encode assembler pseudo-ops via sentinel `match`/`mask` values like `M_CALL`, `M_LI`, `M_Lx`.

- **Risks / maintenance hazards:**
  - This is a hand-maintained, extremely large declarative table; duplication and adjacency rules make regressions easy when adding new instructions or aliases.
  - Small matcher bugs can silently widen acceptance of illegal encodings, especially for compressed, Zacas, vector-mask, and vendor-specific forms.
  - The same mnemonic often appears many times with different ISA classes and operand strings; reordering can change assembler resolution without compile-time errors.
  - Header macro drift in `opcode/riscv.h` would have outsized impact because this file hardcodes many field assumptions.
  - Partial chunk ends mid-table, so any invariants enforced later in the file are not visible here.

- **Study notes:**
  - Read this file as a data-driven grammar, not conventional control-flow code.
  - Start from `match_opcode`, then inspect the small custom predicates; those explain most “why is this alias legal?” questions.
  - For any mnemonic family, compare rows by operand string, ISA class, and `INSN_ALIAS`/`INSN_MACRO` flags before looking at encodings.
  - The operand-format DSL and `MATCH_*`/`MASK_*` definitions in `opcode/riscv.h` are the key companion material for understanding this table.

### Chunk 2: `chunk-07d54a945142-00002-of-00002`

## `sources/binutils-gdb/opcodes/riscv-opc.c`

This chunk is the tail of the RISC-V opcode definition data. It primarily extends the main opcode table with vendor-specific instructions, then defines `riscv_insn_types[]`, the format table used by the `.insn` directive.

Purpose:
- Encodes assembler/disassembler metadata as table rows: mnemonic, XLEN restriction, ISA/extension class, operand syntax string, `MATCH_*`/`MASK_*` bit patterns, matcher callback, and flags.
- Covers a very large block of T-Head vector instructions (`th.*`), then smaller Ventana (`vt.*`), SiFive (`sf.*`), and MIPS custom extensions.
- Ends the main opcode list with a sentinel `{0, ...}` and starts `const struct riscv_opcode riscv_insn_types[]`, which maps `.insn` format names like `r`, `i`, `s`, `sb`, `u`, `uj`, and compressed forms `cr`/`ci`/`cj` to operand grammars.

Important symbols/configuration:
- Matcher callbacks:
  - `match_opcode` is the default exact/masked matcher.
  - `match_vs1_eq_vs2` and `match_vd_eq_vs1_eq_vs2` support aliases that only apply when register fields coincide.
  - `NULL` matcher appears in macro rows (`INSN_MACRO`) and `.insn` format rows.
- Flags:
  - `INSN_DREF` marks memory-reference instructions.
  - `INSN_ALIAS` marks alternate spellings layered over existing encodings.
  - `INSN_MACRO` marks synthetic assembler expansions, e.g. `th.vmsge.vx` using `M_VMSGE`.
- ISA gating:
  - Rows are partitioned by `INSN_CLASS_*` such as `INSN_CLASS_XTHEADVECTOR`, `INSN_CLASS_XTHEADZVAMO`, `INSN_CLASS_XTHEADVDOT`, `INSN_CLASS_XSFVCP`, `INSN_CLASS_XSFCEASE`, `INSN_CLASS_XMIPSLSP`.
  - This is the main mechanism that ties mnemonics to enabled extensions.
- Operand syntax strings are compact encodings consumed elsewhere, e.g. `Vd,0(s)Vm`, `Vd,Vt,VsVm`, `XsO2,Xst,Vd,s`, `O4,F3,F7,d,s,t`. The chunk shows both normal instruction operands and `.insn` bitfield placeholders.

Dependencies and integration role:
- Depends heavily on external `MATCH_*`/`MASK_*` constants and `INSN_CLASS_*` enums/macros defined elsewhere.
- Feeds both assembly parsing and disassembly printing: the same table is used to decide whether text maps to an opcode and whether an opcode prints as a canonical mnemonic or alias.
- The `.insn` table integrates with raw instruction emission support, giving the assembler a declarative grammar for manually specified encodings, including compressed encodings.

Notable visible content:
- Massive T-Head vector coverage:
  - segmented loads/stores, strided/indexed segment ops, fault-first segment loads
  - vector AMOs (`th.vamo*`)
  - integer, widening, saturating, narrowing, compare, reduction, mask, slide/gather/compress, and FP vector ops
  - vendor-specific T-Head dot-product block (`th.vmaq*`)
- Ventana adds only `vt.maskc` and `vt.maskcn`.
- SiFive adds vector coprocessor interface ops (`sf.vc.*`), `sf.cease`, int8 matrix multiply, and ranged FP32-to-int8 clip instructions.
- The file deliberately mixes true opcodes, aliases, and macros in one dispatch table.

Risks:
- This is highly repetitive hand-maintained data; copy/paste mistakes in mnemonic, operand string, or `MATCH_*`/`MASK_*` pairing are easy and hard to detect by inspection.
- Alias rows can shadow canonical forms if ordering or matcher specificity is wrong.
- Extension-class mislabeling would cause instructions to appear/disappear incorrectly based on enabled ISA strings.
- Macro rows like `th.vmsge.vx` are not real encodings; consumers must distinguish them correctly from normal entries.
- The `.insn` format table is effectively ABI/tooling-sensitive grammar: a small operand-string mistake can break raw assembler compatibility.

Study notes:
- Read this file as declarative data, not control flow. The main unit is the row pattern.
- Group by extension block and naming family rather than line-by-line.
- For understanding operand syntax, `riscv_insn_types[]` is the key bridge between mnemonic-level parsing and raw encoding fields.
- The sentinel rows at the end of both arrays are important; table walkers likely rely on them rather than explicit counts.
