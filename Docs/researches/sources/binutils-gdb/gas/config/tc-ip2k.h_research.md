# Research: sources/binutils-gdb/gas/config/tc-ip2k.h

Source group: `group-000185-b03b2e8a6237`
Grouped report: `Docs/researches/groups/group-000185-b03b2e8a6237_research.md`

## `sources/binutils-gdb/gas/config/tc-ip2k.h`
- Purpose: target hook header for the IP2K assembler backend.
- Important configuration: fixed target format `elf32-ip2k`, arch `bfd_arch_ip2k`, big-endian output, numeric local labels enabled, `DIFF_EXPR_OK`, `WORKING_DOT_WORD`, `%` binary literal prefix, and `//` comments enabled.
- Important hooks: `md_apply_fix` is redirected to `ip2k_apply_fix`; `TC_FORCE_RELOCATION` to `ip2k_force_relocation`; `tc_gen_reloc` to `gas_cgen_tc_gen_reloc`; `md_elf_section_flags` to `ip2k_elf_section_flags`; `md_operand` to `gas_cgen_md_operand`.
- Dependencies: assumes CGEN relocation generation and operand handling; imports `flagword`/`bfd_vma` usage through GAS/BFD headers included elsewhere.
- Integration role: exposes the minimal policy choices that make the C file participate in GAS: relocation forcing, section-flag hook, and apply-fix behavior.
- Risks: `EXTERN_FORCE_RELOC` is hard-disabled, so symbol override semantics are intentionally minimal; correctness relies on the C file’s custom relocation policy for code/text references.
- Study notes: most backend behavior is policy expressed as macros here; read this alongside `tc-ip2k.c` to see which GAS extension points are actually exercised.
