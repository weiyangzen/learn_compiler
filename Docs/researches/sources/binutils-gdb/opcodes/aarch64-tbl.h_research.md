# Research: sources/binutils-gdb/opcodes/aarch64-tbl.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/aarch64-tbl.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/aarch64-tbl.h/chunk-44175b186701-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/aarch64-tbl.h/chunk-44175b186701-00002-of-00003_research.md` |
| 3 | 524288-643953 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/aarch64-tbl.h/chunk-44175b186701-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-44175b186701-00001-of-00003`

## `sources/binutils-gdb/opcodes/aarch64-tbl.h`

This chunk is the front half of a large, table-driven AArch64 opcode description header. It defines the operand/qualifier mini-DSL, ISA feature gating, and constructor macros that feed `aarch64_opcode_table[]`; the visible table entries cover core integer ops, AdvSIMD, crypto, floating-point, load/store, memtag, RCPC/LOR/LS64, and part of LSE/LSE128 atomics.

- **Purpose and structure:** the file turns instruction metadata into declarative table rows. `OP0`..`OP6` build operand lists from `AARCH64_OPND_*`, `QLF*`/`QL_*` describe legal qualifier combinations, and macros like `CORE_INSN`, `SIMD_INSN`, `PAUTH_INSN`, `SVE2_INSN`, `MEMTAG_INSN`, etc. populate `struct aarch64_opcode` rows with opcode, mask, class, feature set, operands, qualifiers, flags, constraints, tied operands, and optional verifier hooks.
- **Key dependency/configuration:** it includes `aarch64-opc.h` and hard-requires `VERIFIER` to be defined, so this header is not standalone. All important enums/types/macros used here come from that dependency: `aarch64_feature_set`, `AARCH64_FEATURE*`, operand enums, qualifier enums, instruction-class tags like `addsub_imm`/`asimdsame`, flags such as `F_SF`, `F_ALIAS`, `F_HAS_ALIAS`, `F_INVALID_IMM_SYMS_*`, and verifier/constraint symbols.
- **Qualifier system:** most of the file is qualifier vocabulary. Examples include scalar/core forms (`QL_I3SAMER`, `QL_BF`, `QL_SHIFT`), AdvSIMD lane/type forms (`QL_V3SAME`, `QL_VSHIFTN`, `QL_ELEMENT_FP`), FP conversion forms (`QL_FIX2FP`, `QL_FP2INT`, `QL_INT2FP`), load/store forms (`QL_LDST_R`, `QL_LDST_PAIR_FP`), and large SVE/SME families (`OP_SVE_*`). The embedded SVE naming convention comment is important: operand letters encode whether qualifiers are fixed, varying, predicate suffixes, vector widths, or GPR width classes.
- **Feature gating:** the `static const aarch64_feature_set aarch64_feature_*` block maps ISA extensions to reusable feature-set objects, then short aliases (`CORE`, `FP`, `SIMD`, `SVE2`, `SME2p3`, `FP8`, `TEV`, `MPAMV2`, etc.) make table rows compact. Visible coverage reaches very recent Arm features, so this header is a central compatibility layer for ongoing ISA growth.
- **Integration role:** the visible `aarch64_opcode_table[]` rows show how the rest of the opcode library likely matches/encodes/validates instructions. Each mnemonic often appears in multiple rows for aliases, pseudo-forms, width variants, and feature-specific encodings. Examples visible here: `add`/`mov` aliasing in `addsub_imm`, `fcvtns` split across FP/F16/FPRCVT forms, `tbl`/`tbx` using `QL_TABLE`, and atomic families expanded by extension-specific macros.
- **Important patterns/rules:** alias handling is explicit via `F_ALIAS`, `F_HAS_ALIAS`, `F_PSEUDO`, and conversion flags like `F_CONV`. Immediate validation differs by family through `F_INVALID_IMM_SYMS_1/2/3`. MOPS helpers are especially fragile: comments state some generated instructions “must remain consecutive” because invalid-sequence detection depends on table order, and helper macros inject verifier callbacks such as `VERIFIER (three_different_regs)` and `VERIFIER (two_diff_regs)`.
- **Risks and maintenance notes:** this is highly macro-dense and easy to break with small edits. Opcode/mask mistakes or wrong qualifier lists would silently misencode/misdecode instructions. Ordering-sensitive generated groups are a non-local hazard. Visible duplicate macro definitions such as `OP_SVE_SSSU`, `OP_SVE_SBBU`, and `OP_SVE_VU_HSD` look maintenance-hostile even if their replacements match. Because this is only chunk 1/3, the opcode table is incomplete here and any review of mnemonic coverage or row precedence must wait for later chunks.
- **Study notes:** read one instruction row end-to-end and expand mentally in this order: mnemonic row -> `*_INSN` family macro -> feature alias -> `OP*` operand list -> `QL_*` qualifier family -> flags/verifier. Good anchor examples in this chunk are `CORE_INSN("add", ... addsub_imm ...)`, `SIMD_INSN("tbl", ...)`, `__FP_INSN("fcvtzs", ...)`, and `_LSE_INSN("cas", ...)`, because they exercise aliasing, typed qualifiers, feature gating, and extension-specific constructors.

### Chunk 2: `chunk-44175b186701-00002-of-00003`

## `sources/binutils-gdb/opcodes/aarch64-tbl.h`

This chunk is a dense, data-driven slice of the AArch64 opcode table. It enumerates instruction descriptors rather than executable logic: each macro call records a mnemonic, base opcode, mask, instruction class/decoder hook, operand schema, qualifier tuple, and feature/alias flags. The visible span covers a large expansion area: LSUI/LSE128 atomics, RCPC3, FAMINMAX, core move-wide and PC-relative ops, TME/system ops, extensive SVE/SVE2/SME/SME2 tables, crypto, matrix-multiply, BF16/F8, MOPS/CSSC/HBC/ITE/THE, and LSFE floating-point atomic memory ops.

Important symbols are the descriptor macros and operand/qualifier metadata. Macros like `CORE_INSN`, `_SVE_INSN`, `SVE2_INSN`, `SME_INSN`, `SME2_INSN`, `_LSUI_INSN`, `_LSFE_INSN`, `RCPC3_INSN`, `DOT_INSN`, `BFLOAT16_INSN`, and many feature-specific variants appear to encode ISA gating at table-construction time. Operand builders such as `OP2`, `OP3`, `OP4`, `OP5`, `OP6` pair with operand kinds like `Rt`, `Rd`, `ADDR_SIMPLE`, `SVE_Zd`, `SME_Zdnx2`, `PAIRREG`, `SYSREG`, etc. Qualifier/configuration tokens (`QL_*`, `OP_SVE_*`) describe operand typing/shape, while flags such as `F_ALIAS`, `F_HAS_ALIAS`, `F_PSEUDO`, `F_DEFAULT(...)`, `F_SYS_WRITE`, `F_SYS_READ`, `F_OD(n)`, `F_LSE_SZ`, and `C_SCAN_MOVPRFX` steer aliasing, default operands, lane multiplicity, feature-sensitive decode, and SVE `movprfx` interaction. One especially important visible comment states that `msr` aliases rely on flat alias handling and therefore must appear earlier in the table because normal disassembly is “first match” based.

Dependencies visible in the chunk are entirely table-schema dependencies: this file relies on predeclared macro families, operand enums/tags, qualifier constants, decoder class names (`ic_system`, `sve_misc`, `sme_misc`, `lse_atomic`, `ldst_unscaled`, etc.), and flag definitions supplied elsewhere in the opcode subsystem. Integration-wise, this table is clearly a central registry for assembler/disassembler behavior: it provides operand validation shape, ISA-extension enablement, alias emission/recognition, and decode precedence across overlapping encodings. The chunk’s breadth suggests it is one of the canonical sources for keeping binutils/GDB synchronized with newer Arm architectural extensions.

Main risks in this portion are table-order sensitivity, mask/encoding overlap, and alias complexity. The visible `msr` note explicitly documents a correctness hazard if alias entries are reordered. SVE/SME/SME2 sections are especially high-risk because many mnemonics recur across vector widths, predicated forms, indexed forms, and alias/pseudo forms that differ only by masks or operand kinds. Large families like `ld1*`/`st1*`, `ldff1*`, `ldnt1*`, `mov`/`mova`, and floating-point atomics also invite copy/paste errors in opcodes, masks, or `F_OD` multiplicity. Study notes: read this as declarative schema, not code flow; track one macro family at a time; compare repeated mnemonics by mask and operand tuple; and treat comments about alias handling and “first match” behavior as critical to understanding why seemingly redundant entries must remain in specific order.

### Chunk 3: `chunk-44175b186701-00003-of-00003`

## `sources/binutils-gdb/opcodes/aarch64-tbl.h`

This chunk is the tail of a large declarative AArch64 opcode/operand specification. It does two things visible here: it appends many recent ISA encodings to the master instruction table, then switches to the `AARCH64_OPERANDS` macro block that describes operand kinds, bitfield mappings, and encode/decode metadata.

Important symbols and configuration:
- Instruction-table entries use macro families such as `THE_INSN`, `D128_THE_INSN`, `B16B16_SVE2_INSNC`, `SME2p1_INSN`, `FP8_INSN`, `CPA_INSN`, `POE2_INSN`, `TEV_INSN`, etc.
- Each entry carries the mnemonic, opcode value, mask, operand layout (`OP1`..`OP5`), qualifier/type metadata (`QL_*`, `OP_SVE_*`), and flags like `F_OD(...)`, `F_OPD_SIZE`, `F_ALIAS`, `F_VG_REQ`, `C_SCAN_MOVPRFX`.
- Visible instruction families include RCW/RCWS atomics, SVE/SME BFloat16 ops, SME2.1/2.2/2.3 additions, FP8 conversions and dot/FMA ops, checked pointer arithmetic (`addpt`, `subpt`, `maddpt`, `msubpt`), LUT/LUTI forms, GIC system aliases, POE2/TEV instructions, and many SME TMOP/MOP4 forms.
- The table is explicitly NULL-terminated with `{0, 0, 0, 0, 0, 0, {}, {}, 0, 0, 0, NULL}`.
- The operand section defines `AARCH64_OPERANDS` through `Y(...)` and `X(...)` records. Comments state this is fed into `aarch64-gen` to generate `aarch64_operands`, `aarch64_insert_operand`, and `aarch64_extract_operand`.

Dependencies visible in the chunk:
- Heavy dependence on macro infrastructure defined elsewhere: `THE_INSN`-style constructors, `OPn(...)`, `F(...)`, `FLD_*`, `QL_*`, `OP_SVE_*`, operand flags (`OPD_F_*`), and feature-specific macro families.
- The operand block depends on named inserter/extractor suffixes such as `regno`, `addr_simple`, `sve_addr_rr_lsl`, `sysreg`, `simple_index`, `sve_quad_index`, `sme_za_array`, etc.
- Comments explicitly tie this file to a code generator (`aarch64-gen`), so this header is not just lookup data; it is source for generated assembler/disassembler support.

Integration role:
- This file is an ABI/tooling-critical source of truth for AArch64 instruction decoding/encoding metadata.
- The instruction records likely drive mnemonic matching, operand parsing, disassembly selection, alias handling, and architecture-extension coverage.
- The operand records define how textual operands map onto encoded bitfields and how encoded fields are extracted back into operand info.

Risks and maintenance concerns:
- The visible ISA surface is very broad and versioned (`SVE2p1`, `SVE2p2`, `SVE2p3`, `SME2p1`, `SME2p2`, `SME2p3`, FP8, POE2, TEV). Small mistakes in opcode/mask pairs or feature-macro choice could silently misdecode newer instructions.
- Many entries differ only by tiny opcode/mask/flag changes; this is typo-prone, especially for indexed/register-list SME forms.
- Alias/default behavior is encoded in flags like `F_ALIAS`, `F_DEFAULT(...)`, `F_OPD*_OPT`; incorrect flagging could change printed syntax or accepted assembly without changing raw encoding.
- Operand definitions are tightly coupled to `FLD_*` compositions. A wrong field list in `AARCH64_OPERANDS` would corrupt generated inserters/extractors across all consuming tools.
- The chunk includes comments with spelling issues like “decription”, “extracters”, “ammount”; not functional, but a signal that manual review burden is high.

Study notes:
- Read this as a DSL, not ordinary C logic: the real behavior comes from macro expansion and generator consumption.
- A useful split is: instruction-entry macros define “what encodings exist”, while `AARCH64_OPERANDS` defines “how operands are packed/unpacked”.
- To study a specific mnemonic family, compare opcode, mask, operand list, and flags across neighboring variants; the file is organized in family blocks, which makes deltas visible.
- The operand section is especially important for understanding SVE/SME addressing and indexed-register syntax, because many operand names encode both register shape and bitfield layout, e.g. `SVE_ADDR_RI_S4xVL`, `SME_ZA_array_off3_0`, `SVE_Zm3_22_INDEX`.
