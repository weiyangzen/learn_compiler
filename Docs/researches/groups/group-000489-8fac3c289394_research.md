## `sources/binutils-gdb/include/opcode/rl78.h`
- Purpose: shared RL78 decode ABI for libopcodes users; comments explicitly name the simulator, GDB analyzer, and disassembler. The central contract is `rl78_decode_opcode(...)` filling `RL78_Opcode_Decoded`.
- Important symbols: ISA selector `RL78_Dis_Isa`; register, size, condition, operand-type, and semantic opcode enums; `RL78_Opcode_Operand` with register/addend/bit/condition metadata; PSW bit masks and SFR address constants. `syntax` plus `op[2]` encode printable form and destination/source convention.
- Dependencies/integration/risks: depends only on C ABI and a byte-supplier callback `int (*)(void *)`; consumers must understand enum ordering constraints called out in comments because some register values match instruction encodings. Bitfields (`reg:8`, `bit_number:4`, etc.) and non-`const` `char *syntax` are notable maintenance risks if code assumes stable layout or mutability semantics.

## `sources/binutils-gdb/include/opcode/rx.h`
- Purpose: RX instruction decode interface for libopcodes, again intended for simulator/GDB/disassembler sharing. `rx_decode_opcode(...)` returns a normalized `RX_Opcode_Decoded`.
- Important symbols: `RX_Size`, `RX_Operand_Type`, and a large `RX_Opcode_ID` enum covering integer, branch, string, FP, bit, system, and double-precision forms; condition-code macros `RXC_*`; operand/result structures with up to three operands and explicit flag-update masks `flags_0/flags_1/flags_s`.
- Dependencies/integration/risks: consumers rely on the documented `%`-style `syntax` mini-format and the register-number convention `0..15` GPR, `16..31` control, `32..47` condition codes. Risks are the very broad semantic enum surface, duplicate/no-op opcode variants (`nop2`..`nop7`), and again `char *syntax` plus implicit format-string interpretation.

## `sources/binutils-gdb/include/opcode/s12z.h`
- Purpose: small register-description header for S12Z opcode handling, mostly naming/register-class metadata rather than a full decoder API.
- Important symbols: `PAGE2_PREBYTE` for second opcode page selection; `struct reg` and external `registers[S12Z_N_REGISTERS]`; register enum with Dn/X/Y/S/P/CC* identifiers; register-set bitmasks such as `REG_BIT_Dn`, `REG_BIT_XYS`, `REG_BIT_XYSP`.
- Dependencies/integration/risks: integrates by exporting canonical register numbering and class masks to assembler/disassembler code elsewhere. `#undef REG_Y` is a portability workaround for Solaris headers; that kind of global macro cleanup is easy to miss when refactoring includes.

## `sources/binutils-gdb/include/opcode/s390.h`
- Purpose: declarative opcode/operand table ABI for S/390 and z/Architecture. It defines how opcode tables, operand tables, CPU gating, and jump annotations are represented.
- Important symbols: architecture/CPU enums, instruction flag families (`OPTPARM`, facility flags, jump-class flags, pseudo-mnemonic flag), `struct s390_opcode`, `struct s390_operand`, and operand-flag bits like `S390_OPERAND_GPR`, `PCREL`, `SIGNED`, `VR`. External tables `s390_opcodes`, `s390_opformats`, and `s390_operands` are the main integration surface.
- Dependencies/integration/risks: consumers must combine `modes`, `min_cpu`, opcode/mask bytes, and operand descriptors to assemble/disassemble correctly. The layout is table-driven and compact, but semantics are spread across flag bits, so incorrect table entries can silently affect decoding, operand printing, and branch visualization.

## `sources/binutils-gdb/include/opcode/score-datadep.h`
- Purpose: tiny SCORE hazard/dependency table for assembler-side pipeline checks. It maps mnemonic classes to bubble counts and warning/error behavior.
- Important symbols: `enum insn_type_for_dependency`, `struct insn_to_dependency`, `struct data_dependency`, and the two static tables. In the visible data only `mtcr` is classified specially, and only writes to `"cr0"` introduce a dependency against all following instructions.
- Dependencies/integration/risks: this header is data-only and likely consumed directly by SCORE assembler scheduling/validation logic. Coverage is intentionally narrow here; the main risk is under-modeling hazards, since only one instruction/register pair is represented in the visible table.

## `sources/binutils-gdb/include/opcode/score-inst.h`
- Purpose: shared SCORE instruction encoding constants and operand taxonomy for assembler/linker code. It mixes opcode fragments, operand-shift metadata, instruction classes, and immediate-type enums.
- Important symbols: load/store opcode masks and subopcode constants; `score_insn_type` and `score_data_type` enums describing operand layouts and immediate ranges; operand-shift tags like `OP_SH_REGD`, `OP16_SH_I45`; `insn_class`; external globals `score3` and `score7`.
- Dependencies/integration/risks: comments explicitly say the globals are shared by `tc-score.c` and `elf32-score.c`, so this header is part of a cross-module contract. Risks include the very dense enum namespace, magic numeric encodings, and typographical inconsistencies in comments/names that make manual auditing of encoding rules error-prone.

## `sources/binutils-gdb/include/opcode/sparc.h`
- Purpose: primary SPARC opcode-table contract for GAS/GDB/binutils. It defines architecture taxonomy, opcode table layout, ASI support, capability flags, and encoding helper macros.
- Important symbols: `sparc_opcode_arch_val`, `sparc_opcode_arch`, `sparc_opcode`, `sparc_asi`; architecture helpers like `SPARC_OPCODE_ARCH_MASK` and `SPARC_OPCODE_CONFLICT_P`; instruction flags (`F_DELAYED`, `F_ALIAS`, `F_JSR`, etc.); HWCAP/HWCAP2 feature bits; field-pack macros like `OP2`, `OP3`, `RD`, `RS1`, `SIMM13`.
- Dependencies/integration/risks: depends on `ansidecl.h` and on synchronized definitions in `sparc-opc.c` and ELF hwcap headers, which the comments call out explicitly. This header is central to assembly/disassembly correctness, and the biggest risk is drift between the large operand-grammar comment, the flag bit meanings, and the actual opcode tables.

## `sources/binutils-gdb/include/opcode/spu-insns.h`
- Purpose: X-macro style SPU instruction catalog. It does not define storage itself; instead it expands `APUOP` / `APUOPFB` entries into enums or tables depending on the including context.
- Important symbols: helper macros `_A0`..`_A4` build operand descriptor arrays; each `APUOP` line encodes tag, format, opcode, mnemonic, assembly-argument layout, dependency signature, and execution pipe. The file also documents instruction formats, operand ordering conventions, dependency-digit encoding, and pipeline classes.
- Dependencies/integration/risks: requires prior definition of `APUOP`/`APUOPFB` and the operand-format constants from `spu.h`, so inclusion order matters. It is highly maintainable for shared data generation, but fragile: duplicate mnemonic variants, synonym entries, and heavy macro use mean a small edit can affect enums, assembler parsing, and disassembler tables simultaneously.

## `sources/binutils-gdb/include/opcode/spu.h`
- Purpose: SPU public opcode definitions wrapping the X-macro instruction list and exposing decode helpers. It defines instruction/argument format enums, instruction IDs, and low-level bit extraction macros.
- Important symbols: `spu_iformat`, `spu_aformat`, `enum spu_insns` generated from `spu-insns.h`, `struct spu_opcode`, and extraction macros like `DECODE_INSN_RT`, `DECODE_INSN_I16`, `DECODE_INSN_I9a/I9b`. `SIGNED_EXTRACT` / `UNSIGNED_EXTRACT` are generic field helpers.
- Dependencies/integration/risks: directly includes `"opcode/spu-insns.h"` under temporary macro definitions, so the enum order is mechanically tied to that catalog. The decoding macros are straightforward but easy to misuse because different immediates reuse overlapping bit positions with format-specific sign conventions.

## `sources/binutils-gdb/include/opcode/tic30.h`
- Purpose: complete TMS320C30 assembler/disassembler opcode metadata lives directly in this header, as the `FIXME` comment notes. It includes register tables, indirect addressing forms, base instruction templates, and parallel-instruction templates.
- Important symbols: `tic30_regtab`, `tic30_indaddr_tab`, operand-type bitmasks (`Rn`, `Direct`, `Imm24`, etc.), `insn_template` with `operand_types` and `imm_arg_type`, the very large `tic30_optab`, and `partemplate`/`tic30_paroptab` for parallel forms.
- Dependencies/integration/risks: this is a header-defined data blob rather than a normal extern declaration, so every includer sees static copies; that reduces linkage friction but increases maintenance weight and compile cost. Study the alias-heavy branch/call families and the operand-type bitmasks carefully, because correctness depends on combining flags rather than on strong typing.

## `sources/binutils-gdb/include/opcode/tic4x.h`
- Purpose: full opcode system for TMS320C3x/C4x, including register/condition/indirect tables, operand grammar, class-expansion macros, and the final `tic4x_insts[]` table.
- Important symbols: CPU-detection macros, bitfield extract/insert helpers, register enums/tables, condition and indirect-mode tables, `tic4x_inst` schema, opcode-level flags (`OP_C3X`, `OP_C4X`, `OP_ENH`, etc.), and many class macros (`A_CLASS_INSN`, `M_CLASS_INSN`, `QC_CLASS_INSN`, ... ) that generate repetitive instruction variants.
- Dependencies/integration/risks: the instruction table is macro-generated from a compact operand-language described in the long comment, so parser/disassembler code must interpret the `args` string exactly. Main risks are table complexity, synonym ordering dependence for disassembly output, and the large surface where C3x/C4x/feature-level differences are encoded only by flags.

## `sources/binutils-gdb/include/opcode/tic54x.h`
- Purpose: opcode-template interface for TMS320C54x, focused on operand typing, parallel forms, condition/status symbol tables, and a disassembler lookup API.
- Important symbols: `tic54x_symbol`; `enum optype` with many operand encodings and optionality via `OPT`; `insn_template` with opcode/mask, flags, optional second-word opcode fields, and separate parallel-instruction operand descriptions. Externs expose the main opcode tables, symbol tables, and `tic54x_get_insn(...)`.
- Dependencies/integration/risks: consumers depend on many bit-decoding macros embedded inside `insn_template` definitions (`SHIFT`, `XMEM`, `MMRX`, etc.), plus branch/control flags such as `FL_DELAY`, `FL_PAR`, `FL_EXT`. The design is compact but dense; optional operands and dual opcode words make manual reasoning about matching precedence harder.

## `sources/binutils-gdb/include/opcode/tic6x-control-registers.h`
- Purpose: pure data-definition fragment for TI C6X control registers using an X-macro pattern. It is intended to be included after defining `CTRL`.
- Important symbols: each `CTRL(...)` row supplies control-register name, ISA variant gate, access mode, register number, and a mask/limit field. Examples include `amr`, `csr`, `tscl`, `irp`, `rep`, `ierr`.
- Dependencies/integration/risks: this file depends entirely on the including context for `CTRL`, `tic6x_ctrl`, ISA variant names, and read/write enum names. The table is concise and reusable, but inclusion-order mistakes or mismatched `CTRL` signatures would fail at compile time in non-obvious ways.

## `sources/binutils-gdb/include/opcode/tic6x-insn-formats.h`
- Purpose: declarative instruction-format catalog for TI C6X, again via an inclusion-time macro (`FMT`). It defines both 32-bit and compact 16-bit encodings across D/L/M/S/no-unit instruction classes.
- Important symbols: helper macros for composing field descriptors (`SAT`, `BR`, `DSZ`, `BFLD*`, `COMPFLD`, `FLD`, `CFLDS*`, `SFLDS*`, etc.), followed by many `FMT(...)` entries such as `d_load_store`, `s_branch`, `nfu_loop_buffer`, and numerous compact-format variants. The file ends by undefining all helper macros to avoid namespace leakage.
- Dependencies/integration/risks: this header assumes the existence of `FMT`, `CONCAT2`, `tic6x_field_*`, and compact-field position macros from `tic6x.h`. It is a dense encoding spec rather than executable logic; the main study burden is understanding composite-field assembly and the many near-duplicate compact format variants where a wrong mask/base pair would be hard to spot.
