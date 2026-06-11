# Research: sources/binutils-gdb/gas/cgen.c

Source group: `group-000171-5f0beacdfb41`
Grouped report: `Docs/researches/groups/group-000171-5f0beacdfb41_research.md`

## `sources/binutils-gdb/gas/cgen.c`
- GAS integration layer for CGEN-generated assemblers: operand parsing, queued fixups, instruction emission, reloc generation, and fixup application.
- Important symbols: `gas_cgen_cpu_desc`, `fixups[]`, `gas_cgen_parse_operand`, `gas_cgen_finish_insn`, `gas_cgen_md_apply_fix`, `gas_cgen_tc_gen_reloc`, plus saved-fixup-chain helpers.
- Dependencies: `as.h`, CGEN headers (`cgen-desc.h`, `cgen.h`), symbol/subseg/DWARF subsystems, and target hooks like `md_cgen_lookup_reloc`, optionally `md_cgen_record_fixup_exp`; complex relocation logic is gated by `OBJ_COMPLEX_RELC`.
- Integration role: bridges generic GAS expression/fixup machinery with CGEN’s operand/insn descriptions, allowing generated ISA descriptions to reuse GAS backend infrastructure.
- Risks: queued fixups are bounded by `GAS_CGEN_MAX_FIXUPS`; complex reloc handling builds expression symbols and encoded RELC addends with nontrivial recursion; correctness depends on operand metadata such as `CGEN_OPERAND_PCREL_ADDR`, `RELAX`, and field layouts.
- Study notes: read in order `gas_cgen_parse_operand` -> `queue_fixup*` -> `gas_cgen_finish_insn` -> `gas_cgen_md_apply_fix`; that is the end-to-end operand/fixup lifecycle.
