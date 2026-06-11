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
