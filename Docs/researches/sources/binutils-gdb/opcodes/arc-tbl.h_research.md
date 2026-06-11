# Research: sources/binutils-gdb/opcodes/arc-tbl.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/arc-tbl.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/arc-tbl.h/chunk-234973b03bba-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/arc-tbl.h/chunk-234973b03bba-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/arc-tbl.h/chunk-234973b03bba-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/arc-tbl.h/chunk-234973b03bba-00004-of-00005_research.md` |
| 5 | 1048576-1220614 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/arc-tbl.h/chunk-234973b03bba-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-234973b03bba-00001-of-00005`

## `sources/binutils-gdb/opcodes/arc-tbl.h`

This chunk is a generated-looking opcode definition table for ARC in `libopcodes`. Each entry pairs a mnemonic with a fixed opcode value, mask, ISA availability flags, an instruction class/subclass, operand descriptors, and optional suffix/condition metadata. The leading comments show the human-readable form plus bit layout, and the initializer immediately below encodes the same rule in machine-readable form.

Important visible symbols:
- ISA gating: `ARC_OPCODE_ARC600`, `ARC_OPCODE_ARC700`, `ARC_OPCODE_ARCv2EM`, `ARC_OPCODE_ARCv2HS`
- semantic buckets: `ARITH`, `LOGICAL`, `DSP`, `BRANCH`, `BRCC`, `AUXREG`, `BITSTREAM`, `FLOAT`, `DIVREM`, `KERNEL`, `CONTROL`
- subcategories/feature tags: `NONE`, `SHFT1`, `SHFT2`, `COND`, `DIV`, `DPX`, `DPA`, `CD1`, `CD2`
- operand descriptors: `RA`, `RB`, `RC`, `ZA`, `LIMM`, `LIMMdup`, `UIMM6_20`, `SIMM12_20`, compressed-register forms like `RB_S`, `RC_S`, plus checked forms like `RA_CHK`, `RB_CHK`
- suffix/qualifier descriptors: `C_F`, `C_CC`, `C_D`, `C_T`, and specific branch conditions like `C_CC_EQ`, `C_CC_NE`, `C_CC_LT`

Dependencies and integration role:
- This header clearly depends on struct/enum/macro definitions elsewhere for opcode records, operand kinds, ISA flags, and condition/suffix bits.
- It is central to assembler/disassembler behavior: the table gives matching masks for decode, operand layout for pretty-printing/parse, and ISA constraints for accepting/rejecting instructions.
- The chunk covers multiple encoding families: normal 32-bit ALU ops, compressed `_s` forms, branch/branch-on-compare forms, DSP/bitstream ops, auxiliary register instructions, and floating/DSP hybrid instructions.

Risks and maintenance concerns visible from the chunk:
- Ordering likely matters. There are many overlapping encodings distinguished only by ISA flags, category tags, or slightly tighter masks; a consumer that matches in the wrong order could decode to the wrong mnemonic.
- Duplicate bit patterns are common and appear intentional. Examples include `abssh` vs `abssw`, and repeated `div` entries under both `DIVREM` and `DSP`. That makes table consumers sensitive to architecture filtering and semantic tie-break rules.
- The table is highly hand-maintenance-hostile: every row repeats hex opcode, mask, operand schema, and a binary-pattern comment. Any mismatch between comment and initializer would be hard to spot.
- Special operands like `ZA`, `LIMMdup`, bracket pseudo-operands, and `_CHK` variants imply nontrivial validation rules outside this file.

Study notes:
- Read each row as: mnemonic -> opcode/mask -> ISA scope -> semantic class -> operands -> suffixes.
- The comments are the best entry point: they expose register/immediate fields (`bbb`, `CCCCCC`, `uuuuuu`, `ssssss`) and show when an instruction has optional flag-setting, condition-code, delay-slot, or `.T` forms.
- Patterns repeat systematically across mnemonics: base register-register form, zero-destination form, conditional form, `u6`, `s12`, `limm`, and compressed `_s` variants. Learning one family like `add`/`adc`/`and` makes the rest easier to scan.
- This chunk is only a partial file view; it covers the beginning of the table from `abs` through a truncated `divf` family.

### Chunk 2: `chunk-234973b03bba-00002-of-00005`

## `sources/binutils-gdb/opcodes/arc-tbl.h`

This chunk is a large slice of ARC opcode table data: each row binds a mnemonic to an opcode value, mask, ISA availability, functional unit/category, operand schema, and modifier flags. The comments are part of the specification surface here: they encode the assembly spelling and the exact bit layout, so this header is effectively both decoder metadata and assembler matching data.

Important visible symbols and patterns:
- Table row shape is consistent: `{ "mnemonic", opcode, mask, isa_flags, class, subfeature, { operands... }, { modifiers... } }`.
- ISA/feature gating is explicit in symbols like `ARC_OPCODE_ARC600`, `ARC_OPCODE_ARC700`, `ARC_OPCODE_ARCv2EM`, `ARC_OPCODE_ARCv2HS`.
- Functional grouping is carried by fields such as `DSP`, `MPY`, `FLOAT`, `CONTROL`, `MEMORY`, `ARITH`, `EI`, `ENTER`; subfeature tags include `DIV`, `MPY7E`, `MPY9E`, `DPX`, `DPA`, `SPX`, `SP`, `DP`, `CVT`, `FASTMATH`.
- Operand descriptors are highly normalized: register forms (`RA`, `RB`, `RC`, `ZA`), constrained/duplicated variants (`RA_CHK`, `RB_CHK`, `RBdup`, `LIMMdup`), immediates (`UIMM6_20`, `SIMM12_20`, `UIMM3_23`, `UIMM10_6_S`, `UIMM6_11_S`), and bracketed memory syntax helpers (`BRAKET`, `BRAKETdup`).
- Modifier sets are small but semantically important: `C_F` for `.f`, `C_CC` for condition-code forms, `C_DI16` for `ex<.di>`.
- Short encodings are mixed in via `_s` mnemonics such as `ei_s`, `enter_s`, `extb_s`, `exth_s`, `extw_s`.

Visible instruction families in this chunk:
- Integer/DSP/divide/multiply families: `divf`, `divu`, `dmach*`, `dmpyh*`, `dmpywh*`, `dmulpf`, `dmacpf`, `dmb`, `dsync`, `flag`, `flagacc`, `ffs`, `fls`.
- Packed/half/fixed-point floating-style DSP ops: `dmulh11/12/21/22`, `drsubh*`, `dsubh*`.
- Scalar FP/SP/DP and conversion ops: `fadd/fmul/fsub`, `fsadd/fsmul/fssub`, `fdadd/fdmul/fdsub`, `fddiv`, `fsmadd/fsmsub`, `fdmadd/fdmsub`, `fcvt32`, `fcvt32_64`, `fcvt64`, `fcvt64_32`, `fscmp/fscmpf`, `fdcmp/fdcmpf`, `fssqrt`, `fdsqrt`.
- ARCv2 fast-math approximations: `fmp_*` families such as `fmp_adds`, `fmp_divf`, `fmp_sin/cos/atan/log2/exp2/recip/sqrt` and their `15` variants.

Dependencies and integration role:
- This file depends on predeclared enums/macros/types for ISA masks, unit classes, operand descriptors, and modifier descriptors; none are defined in the chunk, so this data is meant to be consumed by other opcode/assembler/disassembler code.
- Integration is by table lookup and row ordering. The same mnemonic appears many times with different operand patterns and ISA gates, so surrounding code likely linearly or selectively matches rows against syntax and machine word bits.

Notable risks in this chunk:
- There are many intentional duplicates of opcode/mask pairs under different feature tags or architecture masks. Example patterns include `divu` listed for both `DIVREM/DIV` and `DSP/NONE`, and `extw` vs `exth` sharing structure across different ISA subsets. Any consumer that ignores ISA gating or class/subfeature metadata could mis-decode.
- Ordering likely matters for ambiguous encodings, especially zero-register specializations (`ZA`), `LIMM`/`LIMMdup` forms, and conditional-code variants.
- The mask widths vary from broad pattern masks to exact-match masks like `0xFFFFFFFF`; mistakes in generator/editing logic would silently create overlaps.
- Some families appear in both legacy and newer FP encodings (`SPX` vs `SP`, `DPX` vs `DPA`), so tooling must distinguish “extended with `.f` flag semantics” from plain FP operation families.

Study notes:
- Read each family vertically, not row-by-row. Rows are systematic expansions over operands: register/register/register, zero-dest special case, conditional form, `u6`, `s12`, `limm`, `limm+limm`.
- The comments are the fastest way to understand encoding slots: uppercase letters mark register fields, `u`/`s` immediates, `Q` condition bits, `F` flag bit, `D` `.di` bit.
- `*_CHK` and `*dup` markers are important semantic hints: they likely enforce assembler-side register constraints and repeated-field equality during decoding.
- This chunk is data-heavy but not arbitrary; it looks generated or generation-friendly. If researching behavior, compare one mnemonic family at a time and track which dimension changes: ISA, unit/subfeature, operand form, or modifier set.

### Chunk 3: `chunk-234973b03bba-00003-of-00005`

## `sources/binutils-gdb/opcodes/arc-tbl.h`

This chunk is a dense slice of ARC opcode table data, not executable logic. It enumerates instruction encodings for many mnemonics, spanning floating-point (`fsub`), jumps/calls (`j`, `jl`, `j_s`, `jli_s`), loads/prefetch/lock ops (`ld*`, `ldi*`, `llock*`, `prefetch*`), control/aux ops (`kflag`, `lr`, `lp`, `nop`, `mov`), and a very large DSP/MPY family (`mac*`, `mpy*`, `max*`, `min*`, etc.). Each entry pairs a human-readable syntax comment with a table row of the form `{ mnemonic, opcode, mask, arch_flags, class, subclass, operands, suffixes }`, so this file is clearly one of the core declarative sources used to map ARC assembly syntax to binary encodings and back.

Important visible symbols are the architecture gates (`ARC_OPCODE_ARC600`, `ARC_OPCODE_ARC700`, `ARC_OPCODE_ARCv2EM`, `ARC_OPCODE_ARCv2HS`), instruction classes/subclasses (`FLOAT`, `JUMP`, `LOAD`, `DSP`, `MPY`, `ARITH`, `MOVE`, `CONTROL`, `AUXREG`, `LLOCK`, `LOOP`, `CD1`, `CD2`, `LL64`, `MPY1E`, `MPY6E`, `MPY7E`, `MPY8E`, `SHFT1`, `SHFT2`, `SWAP`), operand descriptors (`RA`, `RB`, `RC`, `ZA`, `LIMM`, `LIMMdup`, `SIMM12_20`, `SIMM9_8`, `SIMM13_A16_20`, `UIMM6_20`, `UIMM10_6_S`, `BRAKET`, `RBdup`, `RA_CHK`, `RB_CHK`, `RAD`, short-register forms like `RB_S`/`RC_S`), and suffix/constraint tags (`C_F`, `C_CC`, `C_DHARD`, `C_FHARD`, `C_AA8`, `C_AA21`, `C_ZZ*`, `C_DI*`, `C_X*`, `C_AS`, `C_NE`). The comments encode the canonical syntax and exact bit pattern, while the masks/opcodes encode matcher priority. Repeated rows for one mnemonic show variant explosion by immediate width, `limm` use, condition-code support, delay-slot flags, accumulator/DSP variants, and architecture generation.

Integration-wise, this chunk is almost certainly consumed by ARC assembler/disassembler machinery in `opcodes/` and must stay synchronized with operand decoders, pretty-printers, and ISA feature handling defined elsewhere. The main risk is silent semantic drift: because the file is repetitive and table-driven, a single wrong mask, operand tag, or arch flag can misassemble or misdisassemble valid instructions without obvious compile-time failure. Duplication is especially high in the `mac*`/`mpy*` families and in paired ARC600/700 vs ARCv2 rows, so edits are prone to copy/paste errors, overlapping matches, or incorrect availability gating. Study notes: read this as schema data, not algorithmic code; compare families horizontally to understand the tuple fields; pay attention to how `LIMM`/`SIMM`/`UIMM` variants are expressed, how `ZA` encodes zero-register destinations, and how comments plus masks together define the ABI-relevant binary contract.

### Chunk 4: `chunk-234973b03bba-00004-of-00005`

## `sources/binutils-gdb/opcodes/arc-tbl.h`

This chunk is a dense slice of the ARC opcode-definition table: each row maps a mnemonic plus operand form to a fixed opcode word, mask, ISA availability flags, functional class/subclass, operand descriptors, and suffix/constraint flags. The visible region covers a large middle section of the ISA, especially multiply/DSP forms (`msub*`, `mul*`, `qmach*`, `qmpyh*`, vector ops), arithmetic/logical core ops (`neg`, `or`, `rsub`, `sub*`, `subs*`, `sbc*`), comparison/set-condition families (`rcmp`, `tst`, `seteq/setge/setgt/seths/setle/setlo/setlt/setne`, generic `setcc`), control/kernel instructions (`nexttask`, `seti`, `sflag`, `sleep`, `sync`, `swi`, `rtie`), AUX-register store `sr`, and memory-store encodings (`st`, `std`, short `st*_s` forms).

Important visible symbols/patterns:
- ISA gating is encoded in flags like `ARC_OPCODE_ARC600`, `ARC_OPCODE_ARC700`, `ARC_OPCODE_ARCv2EM`, `ARC_OPCODE_ARCv2HS`.
- Functional grouping uses categories/subfeatures such as `DSP`, `MPY`, `DIVREM`, `LOGICAL`, `ARITH`, `STORE`, `CONTROL`, `KERNEL`, `AUXREG`, `SCOND`, with secondary tags like `DIV`, `MPY9E`, `CD1`, `SHFT1`, `SHFT2`, `LL64`.
- Operand descriptors are table-driven: `RA`, `RB`, `RC`, `ZA`, `LIMM`, `LIMMdup`, `RBdup`, `RB_CHK`, `RA_CHK`, `UIMM6_20`, `SIMM12_20`, short-form operands like `RB_S`, `RC_S`, `ZA_S`, addressing markers like `BRAKET`/`BRAKETdup`, and width-specific immediates (`UIMM7_A32_11_S`, `SIMM9_8`, `W6`, `RCD`).
- Suffix/constraint flags encode optional syntax/features such as `C_F`, `C_CC`, `C_DI16`, `C_AA27`, `C_ZZ29`, `C_ZZ_D`, `C_ZZ_B`, `C_ZZ_H`, `C_NE`, `C_CC_NE`.

Dependencies/integration role:
- This header is clearly consumed by ARC assembler/disassembler logic as declarative instruction metadata rather than executable logic.
- The operand/suffix enums and ISA feature constants must match shared definitions elsewhere in the opcode subsystem; this table is only meaningful in combination with those decoders/printers.
- Integration depends heavily on row order and mask specificity because many encodings overlap by ISA, alias, or operand spelling.

Risks visible in this chunk:
- There are many duplicate or near-duplicate encodings with different semantic groupings or operand spellings, for example `mul64`, `rem`/`remu`, `negsh` vs `negsw`, `normh` vs `normw`, `sexh` vs `sexw`, and generic `setcc` overlapping specialized `seteq`/`setlt`-style rows. Any reorder can change canonical disassembly or parsing precedence.
- Some encodings differ only by architecture gate or a single flag bit; mistakes here would silently expose instructions on the wrong ARC variant.
- Short-form and zero-register aliases (`ZA`, `ZA_S`) are represented as separate rows, so maintenance must preserve both compact syntax and full syntax behavior.
- Store/AUX-register forms combine addressing decorators (`.di`, `.aa`, `<zz>`) with immediate shape changes, making mask errors especially dangerous for ABI-relevant code generation/disassembly.

Study notes:
- Read this file as a data DSL: mnemonic + opcode/mask + ISA mask + operand schema.
- The chunk shows systematic generation patterns: for most mnemonics there are families for register, `u6`, `s12`, `limm`, conditional-code, and zero-destination forms.
- The `set*`/`setcc` area is a good example of specialization layered over a generic comparator encoding space.
- The `st`/`std` rows are the most ABI-sensitive part here because they encode address mode, width, and short/long instruction variants in one place.

### Chunk 5: `chunk-234973b03bba-00005-of-00005`

## `sources/binutils-gdb/opcodes/arc-tbl.h`

This chunk is a declarative opcode-table slice for ARC instructions, not executable logic. Each row maps a mnemonic plus operand form to a fixed encoding/mask pair, architecture gates, instruction-class tags, operand descriptors, and optional suffix/condition flags. The visible range is dominated by ARCv2 DSP/MPY vector-style instructions (`vadd*`, `vsub*`, `vmac*`, `vmpy*`, `vpack*`, `vperm`, shifts/extracts), with a few kernel/control entries (`wevt`, `wlfc`) and generic ALU ops (`xbfu`, `xor`, `xor_s`, `xpkqb`).

Important visible symbols/configuration:
- Architecture/feature gating: `ARC_OPCODE_ARCv2EM`, `ARC_OPCODE_ARCv2HS`, `ARC_OPCODE_ARC600`, `ARC_OPCODE_ARC700`.
- Functional buckets: `DSP`, `MPY`, `KERNEL`, `ARITH`, `LOGICAL`; subfeature tags like `MPY7E`, `MPY8E`, `MPY9E`, `SHFT2`, `NONE`.
- Operand descriptors: register classes such as `RA_CHK`, `RB_CHK`, `RAD`, `RBD`, `RC`, duplicated-register constraints like `RBdup`, `RBDdup`, immediates `UIMM6_20`, `SIMM12_20`, `LIMM`, `LIMMdup`, and zero-register `ZA`.
- Suffix/qualifier flags: `C_CC` for condition-code forms and `C_F` for `.f` flag-setting forms.
- Comments encode the assembly syntax and exact bit layout; the initializer immediately below is the machine-readable version.

Dependencies and integration role:
- This header clearly depends on struct/enum/macro definitions elsewhere in `opcodes` for operand kinds, CPU masks, extension classes, and suffix flags.
- The table is likely consumed by ARC assembler/disassembler codegen/matching paths: assembler-side instruction lookup/validation, disassembler mnemonic selection, and feature gating by selected CPU/extensions.
- The repeated variants per mnemonic show how one logical instruction fans out across operand forms: register/register/register, zero-destination forms, small immediates (`u6`, `s12`), long immediates (`limm`), and conditional forms.

Risks visible in this chunk:
- The file is heavily hand-maintained and repetition-heavy, so copy/paste drift is a real risk: comments, masks, operand descriptors, and feature tags must stay aligned.
- Some mnemonics/encodings intentionally appear multiple times with different feature buckets, notably `vmpy2h`/`vmpy2hu`, where the same encoding is exposed both as DSP and as MPY-extension-gated forms on `ARC_OPCODE_ARCv2HS`; downstream matching order matters.
- Operand-constraint correctness is subtle: `RBdup`/`RBDdup`, `LIMMdup`, and `ZA` encode semantic restrictions that are easy to break if entries are edited mechanically.
- A few visible rows are worth double-checking during study because they look especially copy-paste-prone, for example nearby `vasl2h`/`vasls2h` families where comments/encodings are extremely similar.

Study notes:
- Read each row as: `mnemonic`, `opcode bits`, `mask`, `allowed CPUs`, `major class`, `subfeature`, `operands`, `suffixes`.
- The table is patterned by instruction family; once one family is understood, the rest are template expansions over operand forms.
- For ABI/binary-tooling work, the key data here are the opcode/mask pairs plus CPU/extension guards; those determine exact encoding acceptance and disassembly rendering.
