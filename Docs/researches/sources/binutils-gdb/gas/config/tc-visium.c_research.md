# Research: sources/binutils-gdb/gas/config/tc-visium.c

Source group: `group-000204-6d6f7e0ee954`
Grouped report: `Docs/researches/groups/group-000204-6d6f7e0ee954_research.md`

## `sources/binutils-gdb/gas/config/tc-visium.c`
- Purpose: GAS backend for Visium. It handles Visium-specific syntax, architecture selection, instruction encoding, relocation/fixup creation, branch relaxation, alignment filling, hazard-driven NOP insertion, ELF flags, and DWARF register/CFI support.
- Important state/config: `visium_arch`, `visium_opcode_arch`, `visium_flags`, and `nop_limit` control accepted instruction sets, emitted ELF `e_flags`, and alignment strategy. `previous_dest`, `previous_mode`, `condition_code`, `this_dest`, and `this_mode` model pipeline/delay-slot hazards across instructions.
- Parsing/encoding core: `get_opcode` binary-searches `opcode_table`; `parse_gen_reg`, `parse_fp_reg`, and `parse_cc` binary-search register/condition tables from `opcode/visium.h`; `md_assemble` is a large switch over instruction addressing modes (`mode_d`, `mode_dab`, `mode_ci`, etc.) and encodes a fixed 32-bit instruction word.
- Relocations/fixups: `tc_gen_reloc` exports supported Visium relocation types; `md_apply_fix` resolves data relocs directly and patches instruction fields for `REL16`, `HI16`, `LO16`, and `IM16` variants, converting to PC-relative forms when needed. `visium_pcrel_from_section` and `visium_fix_adjustable` provide GAS hook behavior.
- Relaxation/alignment: only `BRR`-style conditional branch relaxation is handled (`visium_relax_frag`, `md_convert_frag`), mainly to insert a NOP when a GR6 zero-displacement branch would misbehave. `visium_handle_align` can emit raw zeros, a branch over a nop sled, or both, and always recomputes the instruction parity bit.
- ABI/debug integration: `md_begin` maps user arch choice to opcode architecture and ELF flags; `visium_cfi_frame_initial_instructions` seeds CFA rules; `visium_regname_to_dw2regnum` maps Visium names to DWARF register numbers.
- Dependencies visible here: GAS core, `opcode/visium.h`, `elf/visium.h`, DWARF support (`dwarf2dbg.h`, `dw2gencfi.h`), and big-endian number encoding.
- Risks: encoding is heavily branchy and table-dependent, with many manual field insertions and range checks. Silent codegen changes occur via inserted NOPs for hazards and GR6 branch quirks. Any path that mutates instruction bytes must also preserve/update the parity bit.
- Study notes: start with `md_assemble` and group cases by `mode_*`. Then read `md_apply_fix` and `visium_update_parity_bit`. For architecture behavior, `md_parse_option` plus `md_begin` are the relevant control points.
