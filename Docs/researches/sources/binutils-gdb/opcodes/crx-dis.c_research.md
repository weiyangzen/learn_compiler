# Research: sources/binutils-gdb/opcodes/crx-dis.c

Source group: `group-000541-95400beaf2bc`
Grouped report: `Docs/researches/groups/group-000541-95400beaf2bc_research.md`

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
