# Research: sources/binutils-gdb/gas/config/tc-lm32.h

Source group: `group-000185-b03b2e8a6237`
Grouped report: `Docs/researches/groups/group-000185-b03b2e8a6237_research.md`

## `sources/binutils-gdb/gas/config/tc-lm32.h`
- Purpose: target hook header for LM32.
- Important configuration: target format `elf32-lm32`, arch/mach constants, big-endian default, numeric local labels, `WORKING_DOT_WORD`, no custom `md_operand`, `tc_gen_reloc` delegated to CGEN.
- Important hooks: `MD_PCREL_FROM_SECTION` uses section-aware PC-relative calculation; `tc_fix_adjustable` is redirected to `lm32_fix_adjustable`.
- Dependencies: assumes CGEN generic relocation generation and the `lm32_fix_adjustable` policy in the C file.
- Integration role: minimal glue layer exposing LM32’s few policy decisions to GAS.
- Risks: correctness of PC-relative handling depends on GAS using `md_pcrel_from_section` rather than the aborting `md_pcrel_from`.
- Study notes: this header reflects how small the target-specific surface is for LM32 compared with KVX/LoongArch.
