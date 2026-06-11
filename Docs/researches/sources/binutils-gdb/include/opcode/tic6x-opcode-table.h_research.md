# Research: sources/binutils-gdb/include/opcode/tic6x-opcode-table.h

Source group: `group-000490-e6c7e08e5ed8`
Grouped report: `Docs/researches/groups/group-000490-e6c7e08e5ed8_research.md`

## `sources/binutils-gdb/include/opcode/tic6x-opcode-table.h`
- Purpose: macro-driven TI C6X opcode catalog. The file does not define storage itself; it is meant to be included multiple times with caller-provided `INSN`/`INSNE`/`INSNU`/`INSNUE` macros to generate enum members and, elsewhere, full opcode table entries.
- Important symbols: helper macros normalize table entry construction: `RAN`/`FIX*` for fixed-field constraints, `OP*` plus operand aliases like `ORXREG1`, `OWREGD5`, `ORMEMSW` for operand descriptors, and `ENC*` plus `ENC(id, meth, op)` for variable-field encoding rules. It also aliases a few format names and ISA masks (`TIC6X_INSN_C64X_AND_C67X`).
- Visible content: this subset covers a large portion of arithmetic, compare, branch/call/return, load/store, compact 16-bit, software-pipelining, and multiply/pack instructions. Comments record spec corrections and undocumented-but-supported encodings, which is important for assembler/disassembler fidelity.
- Dependencies: relies on names defined in `tic6x.h` and transitively on format/field/coding enums such as `tic6x_field_*`, `tic6x_coding_*`, `tic6x_operand_*`, `tic6x_pipeline_*`, and ISA/flag macros.
- Integration role: this is the single source of truth for opcode metadata used to build `tic6x_opcode_id` and likely the runtime opcode table. The end-of-file `#undef`s are deliberate hygiene so repeated inclusion with different macro meanings is safe.
- Risks: extremely high maintenance surface; correctness depends on matching macro arguments to enum names exactly. Ambiguous mnemonics are split with `INSNE`/`INSNUE`, compact-instruction pseudo bits are implicit in flags/format names, and many entries encode architectural errata or documentation contradictions that are easy to regress.
