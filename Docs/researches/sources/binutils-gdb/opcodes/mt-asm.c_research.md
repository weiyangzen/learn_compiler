# Research: sources/binutils-gdb/opcodes/mt-asm.c

Source group: `group-000568-322f52acb941`
Grouped report: `Docs/researches/groups/group-000568-322f52acb941_research.md`

## `sources/binutils-gdb/opcodes/mt-asm.c`
- Purpose: generated CGEN-based assembler frontend for the `mt` target, covering operand parsing, syntax matching, regex construction, and instruction selection/insertion.
- Important symbols: custom operand parsers `parse_loopsize`, `parse_imm16`, `parse_dup`, `parse_ball`, `parse_xmode`, `parse_rc`, `parse_cbrb`, `parse_rbbc`, `parse_type`; dispatcher `mt_cgen_parse_operand`; syntax parser `parse_insn_normal`; regex builder `mt_cgen_build_insn_regex`; assembler entrypoint `mt_cgen_assemble_insn`; initialization hook `mt_cgen_init_asm`.
- Configuration and encoding model: uses CGEN descriptors/types (`CGEN_CPU_DESC`, `CGEN_FIELDS`, `CGEN_INSN`, `CGEN_SYNTAX`) and reloc codes like `BFD_RELOC_MT_PCINSN8`, `BFD_RELOC_16_PCREL`, `BFD_RELOC_HI16`, `BFD_RELOC_LO16`; `parse_imm16` explicitly supports `%hi16`/`%lo16` relocation operators and signed-vs-unsigned literal handling.
- Dependencies and integration: tied to generated `mt-desc.h`/`mt-opc.h` plus generic CGEN libraries and regex support (`xregex.h`, `libiberty.h`, `safe-ctype.h`); the actual encoding step is delegated through `CGEN_INSERT_FN`.
- Risks: generated code mixes target-specific custom parsing with generic CGEN flow, so edits should go back to the generator input; parser behavior depends on instruction regexes and opcode hash ordering; some diagnostics are generic unless `CGEN_VERBOSE_ASSEMBLER_ERRORS` is enabled.
- Study notes: the file’s real target-specific content is concentrated near the top in the custom parse helpers. The rest is standard CGEN plumbing: regex prefilter, syntax walk, operand parse, then encode-and-select.
