## `sources/binutils-gdb/opcodes/crx-dis.c`
Purpose: CRX disassembler frontend. It reads up to 3 little-endian 16-bit words, matches the encoding against `crx_instruction`, decodes operands through `crx_optab`, and prints mnemonic plus formatted operands via `disassemble_info`.

Important symbols/configuration:
- File-global decode state: `instruction`, `currInsn`, `words[3]`, `allWords`, `processing_argument_number`, `cst4flag`, `size_changed`.
- Decode helpers: `get_number_of_operands`, `getbits`, `getargtype`, `makelongparameter`, `build_mask`, `match_opcode`, `make_argument`, `make_instruction`.
- Formatting helpers: `gettrapstring`, `getcinvstring`, `getregname`, `getcopregname`, `getprocregname`, `getregliststring`, `print_arg`, `print_arguments`.
- Constants/macros shape decoding behavior: `ILLEGAL`, `ESCAPE_16_BIT`, `EXTRACT`, `SBM`; many instruction decisions rely on external flag/mnemonic macros such as `IS_INSN_TYPE`, `IS_INSN_MNEMONIC`, `INST_HAS_REG_LIST`, `REVERSE_MATCH`, `DISPUW4`, `DISPUD4`.

Dependencies:
- `disassemble.h` for `disassemble_info`, memory reads, and address printing hooks.
- `opcode/crx.h` for opcode table/types: `inst`, `ins`, `argument`, `operand_type`, `argtype`, `crx_instruction`, `crx_optab`, `crx_traps`, `crx_regtab`, `crx_copregtab`.
- BFD helpers such as `bfd_getl16` and `bfd_vma`.

Integration role:
- `print_insn_crx` is the exported entry point consumed by binutils disassembly infrastructure.
- This file is table-driven rather than ISA-hardcoded: opcode recognition and operand metadata come from `crx-opc.c`/`crx.h`, while this file handles bit extraction and textual rendering.
- Branch/immediate rendering integrates with generic address printers by computing absolute or PC-relative values and calling `info->print_address_func`.

Risks:
- Heavy reliance on mutable file-scope globals makes the decoder non-reentrant and awkward for concurrent use.
- `match_opcode` linearly scans the opcode table from the end; correctness depends on table ordering and can be fragile when encodings overlap.
- `getregliststring` uses repeated `strcat`/`sprintf` into caller-provided buffers with no explicit bounds checking.
- Some signed/immediate handling is ad hoc, especially `cst4` remapping and branch sign extension; subtle off-by-one or width issues are plausible.
- `get_word_at_PC` silently returns `0` on read failure after invoking only `read_memory_func`; error reporting is weaker than some other disassemblers.

Study notes:
- Start with `print_insn_crx` and trace `get_words_at_PC -> match_opcode -> make_instruction -> print_arguments`.
- `allWords` is treated as a packed 48-bit instruction container; `makelongparameter` is the central extractor.
- Operand semantics are split: extraction is by `argument.type`, but formatting also depends on instruction flags/mnemonic.
- The `cst4flag` and `size_changed` path is the main special case for variable-size encodings and escaped immediates.

## `sources/binutils-gdb/opcodes/crx-opc.c`
Purpose: Static CRX ISA description. It defines the opcode table, register tables, operand metadata, trap names, and `cst4` constant remapping used by both assembler and disassembler logic.

Important symbols/configuration:
- `crx_instruction[]`: master instruction table of `inst` entries. Large macro families (`ARITH_BYTE_INST`, `ARITH_INST`, `SHIFT_INST`, `BRANCH_INST`, `CMPBR_INST`, `LD_REG_INST`, `ST_REG_INST`, `CSTBIT_INST`, etc.) generate dense encoding variants.
- `crx_regtab[]` and `crx_copregtab[]`: textual register maps for GPRs, user regs, config regs, coprocessor regs, and special coprocessor regs.
- `crx_optab[]`: operand catalog mapping operand enum -> bit width, internal argument kind (`arg_ic`, `arg_c`, `arg_r`, etc.), and flags like `OP_SIGNED`, `OP_SHIFT`, `OP_EVEN`, `OP_UPPER_64KB`, `OP_DISPU4`.
- `crx_traps[]`, `crx_cst4_map[]`, `crx_no_op_insn[]`, plus count constants such as `crx_num_opcodes`, `crx_num_regs`, `crx_num_copregs`, `crx_num_traps`, `crx_cst4_maps`.

Dependencies:
- `opcode/crx.h` supplies the enum values, struct layouts, operand identifiers, and instruction flag bits.
- `libiberty.h` and `symcat.h` support helper macros such as `ARRAY_SIZE`, `STRINGX`, and token concatenation.

Integration role:
- This is the authoritative encoding database for CRX. `crx-dis.c` consumes it for matching and formatting, and the assembler side likely shares the same structures.
- Macro-generated variants encode ABI/toolchain-relevant distinctions: operand size, relaxed branch forms, reverse operand ordering, incrementing load/store forms, register-list operations, coprocessor instructions.
- Table order matters because the disassembler performs a reverse linear search; later entries can intentionally shadow earlier ones.

Risks:
- Macro-heavy table construction is compact but hard to audit; a single macro bug replicates across many opcodes.
- Duplicate mnemonics with different encodings are common; decoding correctness depends on `match`, `match_bits`, and flag combinations being exact.
- `crx_cst4_map` has only 14 explicit entries visible here; any consumer must stay aligned with encoded domain assumptions.
- Register aliases (`ra`, `sp`, `ura`, `usp`) share numeric images with numbered registers, so consumers must distinguish display form vs raw encoding carefully.

Study notes:
- Read `crx_optab[]` alongside `crx-dis.c:make_argument`; that pairing explains how operand enums become bit slices and printed operands.
- The instruction macros encode the ISA taxonomy better than prose would: arithmetic, shifts, conditional branches, compare-and-branch, memory, bit ops, reglists, coprocessor, misc.
- `FMT_1`..`FMT_5`, `REVERSE_MATCH`, `RELAXABLE`, `CST4MAP`, `REG_LIST`, and displacement flags are the key control bits to track through the disassembler.
- The terminal `{NULL, 0, ...}` sentinel shows table consumers may scan until null mnemonic, even though counts are also exported.

## `sources/binutils-gdb/opcodes/csky-dis.c`
Purpose: C-SKY disassembler implementation for both instruction decoding and data-region rendering. It handles ELF ISA attribute discovery, mapping-symbol-based code/data switching, opcode lookup, operand formatting, literal-pool decoding, and ABI-name option parsing.

Important symbols/configuration:
- Global decode state: `dis_info` (`mem`, `info`, `opinfo`, `isa`, `value`, `need_output_symbol`), `last_type`, `last_map_sym`, `last_map_addr`, `using_abi`, `mach_flag`.
- Entry points/helpers: `csky_get_disassembler`, `print_insn_csky`, `csky_symbol_is_valid`, `parse_csky_option`.
- Opcode/operand lookup: `csky_get_operand_mask`, `csky_get_mask`, `csky_find_inst_info`, `g_opcodeP`.
- Rendering helpers: `csky_output_operand`, `csky_print_operand`, `csky_print_operands`, `print_insn_data`, `number_to_chars_littleendian`.
- ELF/mapping-symbol support: `get_sym_code_type`, `is_extern_symbol`.

Dependencies:
- Binutils/BFD headers: `disassemble.h`, `elf-bfd.h`, `elf/csky.h`.
- C-SKY opcode metadata from `opcode/csky.h` and `csky-opc.h`; opcode tables `csky_v1_opcodes`/`csky_v2_opcodes` are external.
- `floatformat.h` for decoding embedded float constants and literal pool values.
- `libiberty.h` for utility helpers; standard C headers for formatting and integer types.

Integration role:
- `csky_get_disassembler` inspects ELF attributes (`Tag_CSKY_ISA_EXT_FLAGS`, `Tag_CSKY_ISA_FLAGS`) and returns `print_insn_csky`, binding ISA feature selection to the current binary.
- `print_insn_csky` participates directly in objdump-style flows: parses disassembler options once, updates `info->mach`, uses mapping symbols (`$t`/`$d`) to decide whether bytes are instructions or data, then prints either directives or decoded instructions.
- Operand printing does more than textual formatting: it can dereference literal pools, compute branch targets, print comments with resolved addresses, and choose ABI vs numeric register names.

Risks:
- Extensive mutable global state makes the implementation non-reentrant and sensitive to call ordering across sections/files.
- Mapping-symbol tracking uses globals like `last_map_sym`/`last_map_addr`; this is efficient but easy to desynchronize if disassembly is not monotonic.
- `csky_output_operand` is large and highly stateful, mixing decode, relocation assumptions, memory reads, float decoding, and comment generation; maintenance risk is high.
- Repeated `strcat`/`sprintf` into fixed buffers (`str[256]`, local `buf[128]`) relies on operand text staying within expected sizes.
- Opcode fallback logic increments `g_opcodeP` after a print failure and retries; behavior depends on opcode table ordering and could mask ambiguous encodings.
- Some target computation branches on `IS_CSKY_V1(mach_flag)` and external reloc presence; incorrect `mach_flag` or symbol context changes output materially.

Study notes:
- The top-level control flow is `csky_get_disassembler` for ISA setup, then `print_insn_csky` for per-address decoding.
- A major design feature is code/data coexistence in `.text`: mapping symbols determine whether bytes become `.byte`/`.short`/`.long` or instructions.
- Operand decoding is metadata-driven: masks come from operand descriptors, including recursive “sub-operands” (`HAS_SUB_OPERAND`) for bracketed composite forms.
- Literal-pool and floating-immediate cases are worth special attention; they read target memory and may append address-resolution comments, so the disassembler is not purely local to the current instruction bits.
