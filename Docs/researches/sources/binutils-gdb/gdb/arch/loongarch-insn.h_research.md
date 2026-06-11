# Research: sources/binutils-gdb/gdb/arch/loongarch-insn.h

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arch/loongarch-insn.h`
- Purpose: header-only LoongArch instruction classifier. It mirrors opcode/mask constants from `opcodes/loongarch-opc.c`, generates `is_<insn>_insn(uint32_t)` predicates, then builds higher-level category checks like `is_data_process_insn`, `is_float_insn`, `is_branch_insn`, and atomic/bounds-check groups.
- Important symbols: `OP_*` and `MASK_*` macro tables, `DECLARE_INSN`, and the many aggregate predicates at the end. The design is simple bit-test dispatch: `(insn & mask) == opcode`.
- Dependencies/integration: requires `bool` and `uint32_t` from includers; intended for LoongArch target-dependent decode/classification code inside GDB. It is ABI/tooling-relevant because exact opcode/mask values drive instruction recognition.
- Risks/study notes: this file is large, duplicated data, and manually mirrored from upstream opcode sources, so drift is the main maintenance risk. There are visible alias-style definitions where multiple compare mnemonics share opcodes, and one cosmetic typo-like call site `DECLARE_INSN(screl_d, OP_SCREL_D, MASK_LLACQ_D)` uses the wrong mask name but not obviously the wrong value because both masks are `0xfffffc00` here.
