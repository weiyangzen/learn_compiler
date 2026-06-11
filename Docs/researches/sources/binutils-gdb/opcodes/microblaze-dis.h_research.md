# Research: sources/binutils-gdb/opcodes/microblaze-dis.h

Source group: `group-000565-13b1c0951d5b`
Grouped report: `Docs/researches/groups/group-000565-13b1c0951d5b_research.md`

## `sources/binutils-gdb/opcodes/microblaze-dis.h`
- Purpose: public declarations for the MicroBlaze decode/disassembly helper functions implemented in `microblaze-dis.c`.
- Important symbols/configuration: declares `microblaze_decode_insn`, `microblaze_get_target_address`, and `get_insn_microblaze`; wrapped in `extern "C"` for C++ consumers.
- Dependencies: the declarations use `bool`, `enum microblaze_instr`, and `enum microblaze_instr_type`, but this header does not include the headers that define them.
- Integration role: intended as the small API surface for code that wants decode helpers without directly reaching into the disassembler implementation.
- Risks: include-order fragility is visible from the prompt alone; consumers must already have seen the enum and `bool` definitions or compilation will fail.
- Study notes: this is a thin interface header, not a self-contained one.
