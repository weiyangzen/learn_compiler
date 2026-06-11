# Research: sources/bpf-next/tools/objtool/arch/powerpc/decode.c

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/powerpc/decode.c`
- Purpose: Minimal PowerPC backend for direct branch decoding, basic relocation sizing, and initial CFI setup.
- Important symbols: `arch_decode_instruction()`, `arch_jump_destination()`, `arch_initial_func_cfi_state()`, `arch_reloc_size()`, `arch_reg_name`.
- Dependencies: Uses `bswap_if_needed()`, ELF relocation constants, and objtool core types. Disassembly setup uses BFD PowerPC machines.
- Integration role: Supplies enough decoding for branch/call analysis, but not stack-op reconstruction or hint decoding.
- Risks: `arch_decode_hint_reg()`, `arch_nop_insn()`, `arch_ret_insn()`, and `arch_support_alt_relocation()/arch_find_switch_table()` in sibling files all `exit(-1)`, so several objtool features are effectively unsupported on PowerPC in this subset.
- Study notes: Opcode handling is almost entirely limited to primary opcode `18` (`b/bl/ba/bla`) and ISA extension opcode `1` only affects `insn->len = 8`.
