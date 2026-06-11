# Research: sources/bpf-next/arch/mips/mm/uasm.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/uasm.c`
- Purpose: shared micro-assembler core: opcode metadata, field packers, emit wrappers, label/relocation machinery, and convenience branch helpers.
- Important symbols/config: defines `enum opcode`, `struct insn`, bitfield packers like `build_rs/build_simm`, the macro-generated `uasm_i_*` emitters, address helpers `UASM_i_LA*`, relocation APIs (`uasm_r_mips_pc16`, `uasm_resolve_relocs`, `uasm_copy_handler`), and labeled branch helpers `uasm_il_*`.
- Dependencies/integration: textual-included by both encoding backends; foundational for runtime code generation in `tlbex.c`.
- Risks/study notes: this is infrastructure, so subtle packing or relocation bugs propagate everywhere. The instruction set here is intentionally partial, not a general assembler.
