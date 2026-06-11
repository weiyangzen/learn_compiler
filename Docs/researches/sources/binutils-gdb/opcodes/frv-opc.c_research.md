# Research: sources/binutils-gdb/opcodes/frv-opc.c

Source group: `group-000546-676c6e3fdfef`
Grouped report: `Docs/researches/groups/group-000546-676c6e3fdfef_research.md`

## `sources/binutils-gdb/opcodes/frv-opc.c`

Purpose: machine-generated FR-V opcode implementation for CGEN. It combines ISA classification helpers, VLIW packing/constraint logic, instruction format descriptors (`CGEN_IFMT`), full opcode tables, macro-insn tables, and CPU-descriptor initialization.

Important symbols/configuration:
- `frv_is_branch_major`, `frv_is_float_major`, `frv_is_media_major` and the `*_insn` wrappers classify instructions by per-machine major opcode attributes.
- `fr400_allowed_vliw`, `fr500_allowed_vliw`, `fr550_allowed_vliw` encode legal execution-unit slot combinations; subsets are implicitly allowed.
- `fr{400,450,500,550}_unit_mapping` remap abstract instruction units (`UNIT_IALL`, `UNIT_FM01`, etc.) to machine-realizable units.
- `frv_vliw_reset` selects the active VLIW table and unit mapping from `mach`; `frv_vliw_add_insn` is the central packer/validator.
- Constraint helpers are machine-specific: `fr400_check_insn_major_constraints`, `fr450_check_insn_major_constraints`, `fr500_check_insn_major_constraints`, `fr550_check_insn_major_constraints`.
- `spr_valid` hard-bounds special register numbers to `[0,4095]`.
- `frv_cgen_insn_opcode_table` is the main generated opcode database; `frv_cgen_macro_insn_table` and `frv_cgen_macro_insn_opcode_table` hold aliases like `nop`, `ret`, `cmp`, `mov`.
- `frv_cgen_init_opcode_table` wires opcode/macro tables, regex builders, hash functions, and field sizing callbacks into `CGEN_CPU_DESC`.

Dependencies:
- Heavy CGEN integration via `frv-desc.h`, `frv-opc.h`, `opintl.h`, `CGEN_INSN_*`/`CGEN_IFMT`/`CGEN_OPCODE`.
- Uses BFD machine IDs from `bfd.h`/`elf/frv.h`.
- Memory/error helpers come from `libiberty.h` (`xmalloc`) and opcode error handling (`opcodes_error_handler`).

Integration role:
- This is the core FR-V assembler/disassembler metadata layer. Assemblers use the syntax/opcode tables and macro expansions; disassemblers use the same tables plus hashing and regex metadata; VLIW-aware assembly validation comes directly from the packing code here.

Risks:
- Generated file: manual edits are brittle and likely overwritten.
- Several rules depend on enum ordering/ranges (`major >= ... && major <= ...`, arithmetic in `match_unit`), so descriptor regeneration must preserve enum layout.
- `add_next_to_vliw` relies on sorted VLIW tables and contiguous equal prefixes; table corruption would silently break packing.
- `bfd_mach_frv` is treated specially in packing failure paths, which can mask invalid combinations.
- Duplicate or near-duplicate VLIW rows and many hand-encoded magic constants increase review difficulty.

Study notes:
- Read the file in layers: classification helpers -> VLIW packing -> `CGEN_IFMT` format descriptors -> opcode entries -> macro alias wiring.
- The large opcode table is mostly data: syntax template + format pointer + base encoding constant.
- The real behavioral logic is concentrated in `frv_vliw_add_insn`, `match_unit`, and the machine-specific constraint checks.
