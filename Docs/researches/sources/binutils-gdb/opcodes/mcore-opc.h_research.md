# Research: sources/binutils-gdb/opcodes/mcore-opc.h

Source group: `group-000562-18b1e50cbbbd`
Grouped report: `Docs/researches/groups/group-000562-18b1e50cbbbd_research.md`

## `sources/binutils-gdb/opcodes/mcore-opc.h`
- Purpose: declares the M*Core opcode classification enum and opcode record type, and conditionally defines the full static opcode table when `DEFINE_TABLE` is set.
- Important symbols: `mcore_opclass` is the central decode taxonomy; `mcore_opcode_info` stores `name`, `opclass`, a small `transfer` metadata byte, and the 16-bit base instruction pattern; `mcore_table[]` is the architecture’s mnemonic/encoding registry.
- Table content: mixes real instructions, official aliases (`sub` for `subu`, `add` for `addu`), relaxable branch spellings (`jbt`, `jbf`, `jbr`, `jbsr`), and pseudo/derived aliases (`rts`, `nop`, rotate aliases, `mclri`/`mgeni`/`mseti`/`mtsti`).
- Dependencies/configuration: includes `ansidecl.h`; uses `#ifdef DEFINE_TABLE` to switch between declaration-only inclusion and table instantiation. Consumers like the disassembler rely on the same enum ordering to index masks and operand logic.
- Integration role: this header is the shared ISA description for both assembly and disassembly. `mcore-dis.c` uses `opclass` for masks/printing, and any assembler-side code would use the same table for matching and operand validation.
- Risks: header-based table definition is easy to misuse if `DEFINE_TABLE` is set in multiple translation units; many entries intentionally overlap, so consumer order matters; comments note opclasses such as `JC`, `JU`, `JL`, and `OB2` should not appear in object code; there is a visible inconsistency where the `jsr` entry is `0x00D0` but `MCORE_INST_JSR` is defined as `0x00E0`.
- Study notes: treat `mcore_opclass` as the real interface. The enum order must stay synchronized with consumers like `imsk[]`, and the aliases at the bottom are important because they explain why multiple textual mnemonics can decode to the same base pattern.
