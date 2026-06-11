# Research: sources/binutils-gdb/opcodes/or1k-ibld.c

Source group: `group-000572-0969cc15ac74`
Grouped report: `Docs/researches/groups/group-000572-0969cc15ac74_research.md`

## `sources/binutils-gdb/opcodes/or1k-ibld.c`
- Machine-generated instruction builder/extractor support for or1k. It is the bitfield engine behind operand insertion for assembly-like construction and operand extraction for disassembly.
- Important symbols:
  - Generic helpers `insert_normal` and `extract_normal` implement range checks, sign handling, bit placement, sign extension, and endianness-aware access.
  - `insert_insn_normal` and `extract_insn_normal` walk instruction syntax and delegate each operand to target-specific handlers.
  - `or1k_cgen_insert_operand` and `or1k_cgen_extract_operand` contain the architecture-specific operand packing/unpacking switch statements.
  - Getter/setter adapters `or1k_cgen_get_int_operand`, `or1k_cgen_get_vma_operand`, `or1k_cgen_set_int_operand`, `or1k_cgen_set_vma_operand` expose `CGEN_FIELDS` access by operand enum.
  - `or1k_cgen_init_ibld_table` installs all handler function pointers into `CGEN_CPU_DESC`.
- Dependencies:
  - Uses `or1k-desc.h` enums and bitfield definitions, `or1k-opc.h` for instruction metadata, `cgen/basic-modes.h` for types like `SI`, `HI`, `UHI`, and BFD/disassembler support types.
- Integration role:
  - Shared by assembler-side operand insertion and disassembler-side operand extraction.
  - Implements the real encoding semantics for PC-relative and split-field operands:
    - `disp26` stores `(target - pc) >> 2` and reconstructs `value * 4 + pc`.
    - `disp21` uses 8 KiB page-granular arithmetic via shifts by 13.
    - `simm16-split`/`uimm16-split` divide a 16-bit immediate across bits `25..21` and `10..0`.
    - register-pair operands split into a 5-bit base register plus a 1-bit offset selector.
- Risks:
  - Bit numbering is sensitive to `CGEN_INSN_LSB0_P`; misreading `start`/`length` semantics leads to false debugging conclusions.
  - PC-relative formulas are architecture-specific and easy to get wrong when auditing relocations or branch targets.
  - `insert_normal` range checks differ for `SIGN_OPT`, `SIGNED`, and unsigned fields; incorrect attribute tagging in the descriptor would cause subtle accept/reject bugs.
  - Several operand cases are duplicated (`RAD32F` vs `RADI`, `RDD32F` vs `RDDI`), so semantic distinctions live mostly in hardware typing rather than in bit layout.
- Study notes:
  - This file is the best place to verify exact encoding math.
  - For any operand, check both insert and extract paths to confirm round-trip behavior.
  - The `FLD(...)` recomposition blocks are the clearest examples of how CGEN represents virtual operands on top of physical instruction fields.
