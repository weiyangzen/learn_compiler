# Research: sources/binutils-gdb/gas/config/tc-spu.c

Source group: `group-000201-f2768fed6b28`
Grouped report: `Docs/researches/groups/group-000201-f2768fed6b28_research.md`

## `sources/binutils-gdb/gas/config/tc-spu.c`
- Purpose: GAS backend for IBM SPU assembly. It builds the opcode table from `opcode/spu-insns.h`, parses SPU instruction syntax, emits 32-bit instructions, and creates SPU-specific fixups/relocations.
- Important symbols/configuration: `spu_opcodes[]` is generated via `APUOP`/`APUOPFB`; `struct spu_insn` carries encoded opcode plus up to `MAX_RELOCS` deferred expressions; `arg_encode[]` defines bit positions, ranges, right shifts, and relocation kinds for each operand class; `md_pseudo_table` adds SPU-specific pseudos like `brinfo` and custom `.int/.long/.quad` handling via `spu_cons`; options `--apuasm`, `--mdd1.0`, `--mdd2.0`, `--mdd3.0` toggle compatibility and instruction-set level.
- Dependencies: relies on generic GAS parsing/emission (`expression`, `frag_more`, `fix_new_exp`, `emit_expr`, `dwarf2_emit_insn`), BFD relocation codes such as `BFD_RELOC_SPU_*`, and SPU opcode/enum metadata from `opcode/spu.h`/`opcode/spu-insns.h`.
- Integration role: implements the standard GAS target hooks `md_begin`, `md_assemble`, `md_apply_fix`, `tc_gen_reloc`, `md_pcrel_from`, `md_section_align`, plus SPU alignment filler `spu_handle_align`. It also handles SPU ABI-ish relocation forms like `@h`, `@l`, `%hi`, `%lo`, `@ppu`, and branch hint injection via `.brinfo`.
- Risks: parsing is table-driven but fragile around overload resolution; `md_assemble` walks duplicate mnemonics and escalates to `as_fatal` on argument mismatch. Range checking mixes fatal and warning paths. `$`-prefixed tokens can be silently reinterpreted as symbols after a warning. `spu_cons` has special deferred-expression logic to avoid premature symbol resolution, which is subtle and relocation-sensitive.
- Study notes: follow `md_assemble -> calcop -> get_reg/get_imm -> fix_new_exp -> md_apply_fix`. `arg_encode[]` is the key map from operand class to instruction bitfield and relocation semantics. The branch-related special cases are split between parse-time encoding (`A_S11`/`A_S11I`) and fixup-time relocation packing.
