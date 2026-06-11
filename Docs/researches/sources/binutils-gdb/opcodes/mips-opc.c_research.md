# Research: sources/binutils-gdb/opcodes/mips-opc.c

Source group: `group-000567-ee85119cdfe9`
Grouped report: `Docs/researches/groups/group-000567-ee85119cdfe9_research.md`

## `sources/binutils-gdb/opcodes/mips-opc.c`
Purpose: central opcode/operand registry for GNU `opcodes` MIPS support. It does two things visible here: `decode_mips_operand(const char *p)` maps the operand mini-language used in opcode argument strings to `struct mips_operand` descriptors, and `mips_builtin_opcodes[]` enumerates machine instructions, aliases, and assembler macros with encoding/mask/feature metadata.

Important symbols/configuration:
- `mips_vu0_channel_mask`: exported operand descriptor for PS2 VU0 XYZW channel suffixes.
- `decode_mips_operand`: a dense switch over operand syntax characters (`d`, `s`, `t`, `+...`, `-...`, etc.) that expands via macros like `REG`, `SINT`, `UINT`, `BIT`, `SPECIAL`, `PCREL`, `BRANCH`, `JUMP`, `JALX`. This is the parser for the opcode-table argument DSL.
- `reg_0_map[] = { 0 }`: used by `MAPPED_REG(..., reg_0_map)` for zero-mapped register operands.
- Macro aliases such as `AL`, `LM`, `SM`, `WR_*`, `RD_*`, `I37`, `MSA`, `CRC`, `LEXT`, etc. compress the opcode table and encode hazard/dependency flags, ISA revision membership, ASE membership, CPU-specific enablement, and exclusions.
- `mips_builtin_opcodes[]`: each row is `{name, args, match, mask, pinfo, pinfo2, membership, ase, exclusions}`. The table mixes real encodings, aliases (`INSN2_ALIAS`), and pseudo/macros (`INSN_MACRO`, `M_*` constants).
- `bfd_mips_num_builtin_opcodes`, `mips_opcodes`, `bfd_mips_num_opcodes`: exported globals; `mips_opcodes` is intentionally non-const so callers can append dynamic extensions.

Dependencies:
- Includes `opcode/mips.h` and `mips-formats.h`; those headers define `struct mips_opcode`, `struct mips_operand`, the operand-construction macros used in `decode_mips_operand`, and the many `INSN_*`, `ASE_*`, `FP_*`, `M_*` constants referenced throughout.
- Integrated with assembler/disassembler logic outside this file via the operand DSL and opcode metadata, not by executable logic here beyond operand decoding.

Integration role:
- This file is effectively the ABI/schema for MIPS instruction knowledge inside binutils: assemblers consume the `args` strings and macro entries; disassemblers scan `mips_builtin_opcodes[]` to match bit patterns back to mnemonics.
- Ordering is part of behavior. The comments explicitly note that overloaded instructions must stay contiguous and that register-first vs immediate/label forms must be arranged carefully so assembler/disassembler choose the intended variant.
- Feature gating is encoded inline: ISA levels (`I1`..`I69`), ASEs (`MSA`, `D32`, `EVA`, `CRC`, etc.), and exclusions steer which instructions are legal for a selected target.

Risks:
- High maintenance hazard from order-sensitive semantics. Reordering duplicate mnemonics can silently change parse/disassembly results.
- The operand DSL is compact but opaque; mistakes in `args` strings or `decode_mips_operand` cases are hard to audit and likely fail indirectly.
- Extensive aliasing and opcode collisions are handled by manual placement plus comments; adding new instructions without understanding precedence rules can regress older targets.
- `mips_opcodes` being mutable enables extension but also means consumers may rely on runtime mutation, making global-state behavior harder to reason about.

Study notes:
- Read this file as a declarative database, not normal control-flow code.
- Start with `decode_mips_operand` to learn the argument-string alphabet, then inspect a few opcode rows to connect strings like `"t,o(b)"`, `"+d,+e,+h"`, or `"-m"` to actual operand descriptors.
- The comments above the table are operationally important: they explain why alias rows, macro rows, and conflicting encodings are placed where they are.
- Visible instruction families span base MIPS, Loongson, R5900/VU0, DSP, EVA, MSA, CRC/GINV, MT, virtualization, and r6, showing this is the canonical cross-generation opcode catalog rather than a single-ISA implementation.
