# Research: sources/binutils-gdb/gas/config/tc-moxie.c

Source group: `group-000191-0a32bf8a67ed`
Grouped report: `Docs/researches/groups/group-000191-0a32bf8a67ed_research.md`

## `sources/binutils-gdb/gas/config/tc-moxie.c`
Purpose: GAS backend for Moxie assembly. It tokenizes mnemonics, parses a small set of operand forms, emits instruction words plus fixups, handles endianness options, floating literals, relocation application, and relocation object generation.

Important symbols/configuration:
- `opcode_hash_control`: opcode lookup table built in `md_begin()` from `moxie_form{1,2,3}_opc_info`.
- `target_big_endian`: global runtime switch used by parsing, encoding, and fixup writeback.
- `md_assemble()`: core instruction encoder; dispatches on `opcode->itype` such as `MOXIE_F1_AB`, `MOXIE_F1_A4`, `MOXIE_F3_PCREL`.
- `parse_register_operand()`: accepts `$fp`, `$sp`, `$r0`..`$r13`; returns architectural register index offset by `+2`, so encoding depends on Moxie-specific register numbering.
- `md_apply_fix()`: resolves `BFD_RELOC_{8,16,32}` and `BFD_RELOC_MOXIE_10_PCREL`.
- `tc_gen_reloc()` and `md_pcrel_from()`: backend relocation semantics for linker-visible fixups.

Dependencies:
- GAS core APIs: `expression`, `frag_more`, `fix_new_exp`, `dwarf2_emit_insn`, `as_bad/as_warn`.
- Moxie opcode/ELF definitions from `opcode/moxie.h` and `elf/moxie.h`.
- BFD arch/reloc helpers such as `bfd_set_arch_mach`, `bfd_reloc_type_lookup`.

Integration role:
- This is the target-specific assembler implementation behind `tc-moxie.h` macros.
- Produces ELF32 big/little Moxie objects and emits relocations the linker must understand, especially 10-bit PC-relative branches.

Risks:
- `pending_reloc` is only checked for cleanup; visible code never sets or clears it, so its real lifecycle must be elsewhere or dead.
- Register parsing is strict and somewhat ad hoc; malformed names trigger `ignore_rest_of_line()`, which can mask later diagnostics.
- PC-relative branch range is hard-coded to `[-1024, 1022]` bytes with bit 0 discarded; off-by-one misunderstandings are easy.
- Only `BFD_RELOC_32` and `BFD_RELOC_MOXIE_10_PCREL` are linker-relocatable in `tc_gen_reloc()`; 8/16-bit symbolic operands must be assembly-time constants.

Study notes:
- Operand-class switch in `md_assemble()` is the fastest way to map Moxie syntax to emitted word layout.
- Endianness affects both instruction/fixup placement and byte extraction via `md_number_to_chars()` / `md_chars_to_number()`.
- `md_atof()` emits IEEE words in target order, but only supports `f` and `d`.
