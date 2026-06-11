## `sources/binutils-gdb/include/opcode/mips.h`
- Central MIPS opcode metadata header for GAS/GDB/binutils: instruction field masks, operand type system, opcode table schema, ISA/ASE/chip membership logic, and separate operand grammars for MIPS, MIPS16, and microMIPS.
- Important symbols: `enum mips_operand_type`, `enum mips_reg_operand_type`, operand descriptor structs (`mips_int_operand`, `mips_reg_operand`, `mips_pcrel_operand`, etc.), `struct mips_opcode`, macro-enum IDs for pseudo/macros, and large `args` DSL comments that define assembler/disassembler operand syntax.
- Inline helpers are integration-critical: `mips_insert_operand`, `mips_extract_operand`, `mips_signed_operand`, `mips_decode_int_operand`, `mips_decode_pcrel_operand`, `cpu_is_member`, `isa_is_member`, `opcode_is_member`. These are the semantic core for encoding/decoding and instruction availability filtering.
- Dependencies: `bfd.h` for `bfd_vma`; extern tables/functions (`mips_builtin_opcodes`, `decode_mips_operand`, `decode_mips16_operand`, `decode_micromips_operand`) are defined elsewhere and consume the schemas here.
- Configuration surface is large: `pinfo`/`pinfo2` hazard flags, ISA inclusion/exclusion masks, ASE feature bits, CPU IDs, and special opcode tables for legacy and compressed encodings.
- Risks: the operand-argument mini-language is dense and order-sensitive; `opcode_is_member` treats ISA, ASE, and CPU-extension matches as alternative membership paths after exclusions; inline bit math assumes operand sizes/shifts stay within safe widths; macro IDs and overloaded mnemonic ordering matter for correct assembly choice.
- Study notes: read this as a data model, not just constants. Start with `struct mips_opcode` + operand structs, then the ISA/ASE gating helpers, then the three syntax DSL blocks.

## `sources/binutils-gdb/include/opcode/mmix.h`
- Defines the MMIX opcode-table ABI: special register aliases, instruction categories, operand-shape taxonomy, and `struct mmix_opcode`.
- Important symbols: `struct mmix_spec_reg`, `enum mmix_insn_type`, `enum mmix_operands_type`, `struct mmix_opcode`, extern tables `mmix_opcodes[]` and `mmix_spec_regs[]`.
- Operand typing is unusually semantic: enums mix normal instruction operand layouts with pseudo-directive markers like `mmix_operands_loc`, `mmix_operands_octa`, `mmix_operands_local`, etc., so the same table drives both instruction parsing and MMIXAL-like directives.
- Dependencies/integration: no direct includes; downstream assembler/disassembler code is expected to interpret `operands` and `type` together, and walk `mmix_spec_regs[]` until `name == NULL`.
- Constants like `PUSHGO_INSN_BYTE`, `SETL_INSN_BYTE`, `SWYM_INSN_BYTE`, and `MAX_GREGS` support synthetic instruction generation and register allocation logic outside this header.
- Risks: no include guard; operand enum overloads parsing semantics and pseudo-op identification into one field; correct GNU-vs-MMIXAL syntax behavior depends on comments and external parser logic, not compile-time typing.
- Study notes: focus on how `operands` encodes parser/disassembler behavior; `type` is a separate execution-class hint used mostly for disassembly/presentation.

## `sources/binutils-gdb/include/opcode/mn10200.h`
- Small schema header for Matsushita MN10200 opcode and operand tables.
- Important symbols: `struct mn10200_opcode` (`name`, `opcode`, `mask`, `format`, `operands[8]`), `struct mn10200_operand` (`bits`, `shift`, `flags`), extern tables `mn10200_opcodes[]`, `mn10200_operands[]`, and `mn10200_num_opcodes`.
- Configuration is table-driven: opcode entries carry operand indices rather than embedded bitfield definitions; operand flags distinguish register classes, sign handling, promotion, PC-relative forms, relaxation, memory addresses, etc.
- Dependencies/integration: assembler/disassembler code elsewhere uses `format` plus operand indices to encode/decode instructions; this header only defines the metadata contract.
- Risks: operand semantics are encoded as bit flags with minimal type safety; operand list termination by zero means operand-table index 0 is structurally special; format IDs `FMT_1..FMT_7` are opaque without the consuming implementation.
- Study notes: compare with `mn10300.h`; this is the simpler predecessor with fewer operand classes and no CPU-variant mask.

## `sources/binutils-gdb/include/opcode/mn10300.h`
- Extended MN10300 version of the MN10200 metadata model, adding CPU variants, more operand kinds, and operand non-alias constraints.
- Important symbols: `MN10300_MAX_OPERANDS`, `struct mn10300_opcode`, `no_match_operands`, `machine`, `struct mn10300_operand`, variant IDs `MN103`, `AM30`, `AM33`, `AM33_2`, and many operand flags (`SP`, `SPLIT`, `REG_LIST`, `USP`, `SSP`, `MSP`, `FSREG`, `FPCR`, etc.).
- Integration role: drives opcode selection across processor variants and richer addressing/register forms while still using compact operand-table indirection.
- Dependencies: no includes; consumers must understand `format`, `machine`, and operand flags together to validate encodings.
- Risks: `no_match_operands` is compact but subtle; variant support is additive-only in this view, so exclusions/overlaps must be handled externally; like MN10200, zero-terminated operand index arrays make table index 0 special.
- Study notes: this header is best read as “MN10200 plus more dimensions”: machine filtering, floating-point/system registers, split operands, and operand alias constraints.

## `sources/binutils-gdb/include/opcode/moxie.h`
- Declares the compact opcode classification used to decode Moxie form1/form2/form3 instructions.
- Important symbols: instruction-shape constants (`MOXIE_F1_*`, `MOXIE_F2_*`, `MOXIE_F3_*`, `MOXIE_BAD`), `moxie_opc_info_t`, and extern form tables `moxie_form1_opc_info[128]`, `moxie_form2_opc_info[4]`, `moxie_form3_opc_info[16]`.
- Integration role: the decoder can dispatch first by instruction form and then by a small fixed lookup table keyed by opcode bits; `itype` encodes operand layout rather than ISA feature level.
- Dependencies: none in the header; all semantics live in the external tables and the decoder using them.
- Risks: instruction taxonomy is comment-defined and numeric; no flags for CPU variants or extensions; table sizes are fixed and part of the ABI, so opcode-space growth would require structural changes.
- Study notes: this is intentionally minimal. The key is understanding that the table index space is split by encoding form, not by mnemonic.

## `sources/binutils-gdb/include/opcode/msp430-decode.h`
- Defines the structured decode result for MSP430 instructions and the API `msp430_decode_opcode`.
- Important symbols: `MSP430_Opcode_ID`, `MSP430_Operand_Type`, `MSP430_Register`, `MSP430_Condition`, `MSP430_Opcode_Operand`, `MSP430_Opcode_Decoded`, and flag constants `MSP430_FLAG_C/Z/N/V`.
- Integration role: unlike plain opcode tables, this header exposes a semantic decoder result with status-flag behavior, repeat semantics, operand addressing modes, 430x compatibility mode handling, and decoded syntax text.
- Dependencies: C/C++ linkage wrapper only; the decoder callback `int (*)(void *)` suggests external memory-fetch or extension-word acquisition during decode.
- Risks: `syntax` is a mutable `char *`, not `const char *`; bitfields in `MSP430_Opcode_Operand` and `MSP430_Opcode_Decoded` depend on compiler layout; semantics like `repeat_reg`, `ofs_430x`, and `zc` are subtle and easy to mishandle in simulators or analysis tools.
- Study notes: this file is the semantic counterpart to `msp430.h`. Read this for decoded meaning, and `msp430.h` for static opcode-table definitions.

## `sources/binutils-gdb/include/opcode/msp430.h`
- Static opcode table and operand-expression metadata for MSP430/MSP430X assembly.
- Important symbols: `enum msp430_expp_e`, `struct msp430_operand_s`, extension-word flags `BYTE_OPERATION` and `IGNORE_CARRY_BIT`, `struct msp430_opcode_s`, `MSP_INSN` macro, and the in-header `msp430_opcodes[]` table.
- The table mixes base MSP430 instructions, synthetic/polymorphic mnemonics, MSP430X extension-word instructions, MSP430X synthetic instructions, address instructions, repeat pseudo-op `rpt`, and a terminating `{ NULL, ... }`.
- Dependencies/integration: references `expressionS` unless `DASM_SECTION` is defined, so assembler builds see richer operand state than disassembler-oriented builds.
- Risks: `msp430_opcodes[]` is `static` in a header, so every translation unit gets a private copy; negative `fmt` values overload format with ISA-generation meaning; many mnemonics alias the same binary opcode and rely on external assembler/disassembler policy.
- Study notes: the opcode table is the main artifact. Pay attention to comments around negative formats and the use of `insn_opnumb` as extra semantic tagging for some instruction families.

## `sources/binutils-gdb/include/opcode/nds32.h`
- Dense bitfield and opcode construction header for Andes NDS32, covering both 32-bit and 16-bit encodings.
- Important symbols: register aliases (`REG_TA`, `REG_FP`, `REG_SP`), bitfield helpers (`__MF`, `__GF`, `__SEXT`), instruction constructors (`N32_TYPE*`, `N16_TYPE*`, `N32_ALU1`, `N32_BR*`, etc.), extractors (`N32_OP6`, `N32_IMM*`, `N16_RT*`), large opcode enums `n32_opcodes` and `n16_opcodes`, plus many legacy `INSN_*` constants.
- Dependencies: uses `ATTRIBUTE_UNUSED`, presumably from toolchain headers; no includes here, so consumers rely on surrounding environment.
- Integration role: this is both a public encoding DSL and a decode helper layer; external assembler/disassembler/simulator code can synthesize, classify, and inspect instructions without hardcoding bit positions.
- Risks: the header is large and duplicative by design; deprecated `INSN_*` macros remain for compatibility and can diverge from preferred `N32_`/`N16_` constructors; register remap tables (`nds32_r45map`, `nds32_r54map`) make compressed-encoding handling easy to misuse if not checked with `N32_IS_*` guards.
- Study notes: separate the file into three parts mentally: generic bitfield helpers, 32-bit encoding families, 16-bit encoding families. Ignore deprecated constants on first pass.

## `sources/binutils-gdb/include/opcode/nfp.h`
- Classifier header for Netronome Flow Processor instruction words, focused on ME 2.7 and 2.8 instruction-format detection.
- Important symbols: paired `NFP_ME27_*` and `NFP_ME28_*` mask/value macros for CMD, ALU_SHF, ALU, IMMED, LD_FIELD, CTX_ARB, LOCAL_CSR, BRANCH, BR_BYTE, BR_BIT, BR_ALU, and MULT; `nfp_cmd_mnemonic`.
- Dependencies: `bfd.h`, `<stdint.h>`, and `"elf/nfp.h"`; the 64-bit instruction representation is central.
- Integration role: fast instruction-family classification before deeper decode, and a mnemonic record type likely used by command-preprocessor parsing or pseudo-op mapping.
- Risks: ME27 and ME28 differ only in some masks, so copy/paste maintenance risk is high; the macros assume `instr` is already a 64-bit value; the file is classification-heavy but not a full operand schema, so downstream code must add substantial interpretation.
- Study notes: compare the paired mask/value sets to see architectural drift between ME27 and ME28; that is the main information encoded here.

## `sources/binutils-gdb/include/opcode/np1.h`
- In-header GOULD NPL opcode table used directly by GDB-style disassembly/assembly support.
- Important symbols: `struct gld_opcode`, the full `gld_opcodes[]` definition, `numopcodes`, and `endop`.
- Integration role: unlike table-schema headers, this file ships concrete opcode data inline; `args` is a compact operand-format DSL and `length` encodes 2-byte vs 4-byte instruction length.
- Dependencies: none explicit; consumers must understand operand characters like `r`, `R`, `b`, `A`, `X`, `I`, `O`, `S`.
- Risks: `gld_opcodes`, `numopcodes`, and `endop` are non-`static` definitions in a header, which will cause multiple-definition problems if included by more than one translation unit; operand grammar is comment-documented only; table ordering is a correctness requirement for the assembler.
- Study notes: treat this as data, not API. The most important fields are `mask`, `args`, and ordering constraints.

## `sources/binutils-gdb/include/opcode/ns32k.h`
- National Semiconductor 32k opcode table header with a very rich operand-string language and a fully populated in-header `ns32k_opcodes[]`.
- Important symbols: default addressing-mode macros `DEF_MODEC`/`DEF_MODEL`, `struct ns32k_opcode`, operand-language documentation (`F/L/B/W/D/A/I/Z/d/b/p/q/i/...`), `ns32k_opcodes[]`, `MAX_ARGS`, `ARG_LEN`.
- Integration role: the assembler matches mnemonics via this table, then parses operands according to the compact string format and default-mode fields; disassembler logic uses opcode size/seed and operand descriptors.
- Dependencies: controlled by feature macros like `SEQUENT_COMPATABILITY` and `NS32K_SVC_IMMED_OPERANDS`, so this header’s effective instruction set is build-config sensitive.
- Risks: the operand DSL is powerful but fragile; table entries are concrete definitions in a header, so linkage discipline matters; compatibility macros change operand semantics for specific mnemonics like `bsr` and `svc`.
- Study notes: first read the operand-language comment carefully; the table is otherwise hard to interpret. `default_args`, `default_modec`, and `default_model` are unusual and important.

## `sources/binutils-gdb/include/opcode/pdp11.h`
- Compact schema header for PDP-11 opcode tables and instruction-set extension tagging.
- Important symbols: opcode operand-shape constants (`PDP11_OPCODE_*`), extension IDs (`PDP11_BASIC`, `PDP11_EIS`, `PDP11_FPP`, etc.), `struct pdp11_opcode`, and extern tables `pdp11_opcodes[]`, `pdp11_aliases[]`.
- Integration role: separates syntax shape (`type`) from architectural availability (`extension`), letting assembler/disassembler choose valid mnemonics for a configured PDP-11 subset.
- Dependencies: none explicit; concrete tables live elsewhere.
- Risks: `extension` values are plain small integers used as array indices per comment, so ABI stability matters; operand `type` is coarse and requires external logic for actual addressing-mode parsing.
- Study notes: this header is mostly taxonomy. The interesting part is the explicit distinction between canonical opcodes and aliases.

## `sources/binutils-gdb/include/opcode/pj.h`
- picoJava opcode argument-encoding header with compact operand-attribute macros and a flexible opcode record.
- Important symbols: operand encodings `O_16`, `O_U16`, `O_R16`, `O_8`, `O_R32`, etc.; extractor macros `ASIZE`, `PCREL`, `UNS`; `pj_opc_info_t`.
- Integration role: each operand attribute packs relocation kind, size, pcrel-ness, and signedness into one byte-like value; opcode entries may point either to a mnemonic string or a formatting function.
- Dependencies: none explicit.
- Risks: heavy bit packing and the union field make misuse easy; `opcode_next` suggests multiword or prefix relationships that are not self-explanatory here; comments are minimal about how relocation codes map to assembler backends.
- Study notes: this file is more of a tiny encoding ABI than a full opcode model. Focus on how operand metadata is compressed.

## `sources/binutils-gdb/include/opcode/pn.h`
- GOULD PN/PowerNode counterpart to `np1.h`, with a concrete opcode table embedded in the header.
- Important symbols: `struct gld_opcode`, `gld_opcodes[]`, `numopcodes`, `endop`, and the same operand-format DSL used by the GOULD family headers.
- Integration role: direct source of assembler/disassembler opcode definitions, including memory, arithmetic, control-flow, and system instructions.
- Dependencies: none explicit beyond the operand parser implemented elsewhere.
- Risks: same structural issue as `np1.h`: non-`static` definitions in a header invite multiple-definition errors; operand comments and table ordering are part of correctness but not machine-checked; some entries appear typo-prone (`"r.xOA,X"` for `camw`).
- Study notes: compare with `np1.h`; the shared `gld_opcode` shape suggests reused parser/disassembler infrastructure with architecture-specific tables only.

## `sources/binutils-gdb/include/opcode/ppc.h`
- Major PowerPC opcode ABI header: opcode tables, operand tables, CPU/feature flags, VLE/LSP/SPE2 support, and helper macros for classic and prefixed instructions.
- Important symbols: `ppc_cpu_t`, `ppc_opindex_t`, `struct powerpc_opcode`, extern tables (`powerpc_opcodes`, `prefix_opcodes`, `vle_opcodes`, `lsp_opcodes`, `spe2_opcodes`), `struct powerpc_operand`, massive `PPC_OPCODE_*` feature bitmap set, operand flags `PPC_OPERAND_*`, and helpers like `PPC_OP`, `PPC_PREFIX_P`, `VLE_OP`, `ppc_optional_operand_value`.
- Dependencies: `<stdint.h>`; external parser `ppc_parse_cpu`; consumers define the real opcode/operand tables elsewhere.
- Integration role: this is the central contract between assembler/disassembler code and the data tables. It supports multiple instruction widths, optional operands, custom insert/extract callbacks, and feature/deprecation gating.
- Risks: feature bitmap space is huge and semantically layered; optional operand handling is subtle, especially `PPC_OPERAND_NEXT` and `PPC_OPERAND_OPTIONAL32`; custom insert/extract hooks mean not all operands follow simple bitmask/shift rules; prefixed/VLE/LSP/SPE2 paths make decode routing complex.
- Study notes: read in this order: `struct powerpc_opcode`, feature flags, `struct powerpc_operand`, operand flags, then the VLE/prefix helper macros. This header is mostly framework, not concrete instruction data.

## `sources/binutils-gdb/include/opcode/pru.h`
- Full PRU instruction-definition framework: opcode metadata, instruction formats, register descriptors, field masks/shifts, format-specific subopcodes, and match macros.
- Important symbols: `enum pru_core_revision`, `enum overflow_type`, `enum opcode_format_type`, `enum pru_instr_type`, `struct pru_opcode`, macro flags `PRU_INSN_MACRO` and `PRU_INSN_LDI32`, `struct pru_reg`, field helpers `GET_INSN_FIELD`/`SET_INSN_FIELD`, many `OP_MASK_*`/`OP_SH_*` macros, and match macros like `OP_MATCH_ADD`, `OP_MATCH_XIN`, `OP_MATCH_QBGT`, `OP_MATCH_LBBO`.
- Dependencies: `bfd.h`; external tables `pru_opcodes[]`, `pru_regs[]`, and `pru_find_opcode`.
- Integration role: assembler, disassembler, simulator, and overflow diagnostics all share this header. Comments explicitly tie `pru_instr_type` to simulator indexing and `overflow_msg` to relocation/fixup reporting.
- Risks: many instruction meanings are encoded in operand-letter DSL strings; multiple format families share generic fields, so wrong mask/match combinations can silently misdecode; `LDI32` being the only 64-bit-emitting macro is a special-case that downstream code must honor.
- Study notes: start with `struct pru_opcode`, then the operand-letter comment, then the format/match macro families. The header is well organized around format types.

## `sources/binutils-gdb/include/opcode/pyr.h`
- Early Pyramid opcode-table header with an embedded opcode array and a bitmask model for legal operand-mode combinations.
- Important symbols: `struct pyr_datum`, `pyr_insn_format`, operand-mode mask comments, convenience masks (`GEN_TO_REG`, `ANY`, `CONVERT`, etc.), `struct pyr_opcode`, `pyr_opcodes[]`.
- Integration role: each opcode entry defines mnemonic, operand count, operand-format string, legal mode bitmask, and compact opcode byte; the comments imply the assembler/disassembler interprets operands via mode masks rather than a richer per-operand schema.
- Dependencies: none explicit.
- Risks: many entries still use `UNKNOWN` masks, so validation is incomplete by design; `pyr_opcodes[]` is a non-`static` header definition; comments openly describe the file as an initial attempt, and the trailing disabled block shows large gaps in operand understanding.
- Study notes: this file is historically informative as much as technically useful. The mode-mask comment is the real key; the opcode table itself is sparse and partially provisional.
