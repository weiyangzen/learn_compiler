# Research: sources/binutils-gdb/opcodes/mep-asm.c

Source group: `group-000562-18b1e50cbbbd`
Grouped report: `Docs/researches/groups/group-000562-18b1e50cbbbd_research.md`

## `sources/binutils-gdb/opcodes/mep-asm.c`
- Purpose: machine-generated CGEN assembler front-end for the Toshiba/MeP target. It parses operands, expands a small macro language, builds mnemonic regexes, and assembles matched instructions into encoded bytes plus relocations.
- Important symbols: custom parsers such as `parse_csrn`, `parse_tpreg`, `parse_spreg`, `parse_mep_align`, `parse_lo16`, `parse_zero`, `parse_unsigned7`, and `parse_cdisp10`; top-level hooks `mep_cgen_parse_operand`, `mep_cgen_init_asm`, `mep_cgen_build_insn_regex`, `parse_insn_normal`, and `mep_cgen_assemble_insn`.
- Relocation/config handling: `%lo()`, `%hi()`, `%uhi()`, `%sdaoff()`, and `%tpoff()` are parsed explicitly and converted into MeP-specific BFD relocation requests such as `BFD_RELOC_MEP_LOW16`, `...HI16S`, `...GPREL`, and `...TPREL`. Alignment-sensitive operands are validated by operand kind, which is ABI-relevant for PC-relative and small-data/TLS addressing.
- Macro processor: the file implements a lightweight textual expander for `%sizeof`, `%startof`, and `%align4`, with one-level “expand then parse operand” wrapping via `mep_cgen_expand_macros_and_parse_operand`. This is local assembler syntax support, not general preprocessing.
- Integration role: sits between CGEN-generated opcode tables/descriptors (`mep-desc.h`, `mep-opc.h`) and generic binutils infrastructure (`bfd`, relocations, regex, opcode insertion). `mep_cgen_assemble_insn` hashes by mnemonic, filters unsupported/relaxable insns, parses fields, and delegates final bit insertion to CGEN callbacks.
- Risks: generated file, so edits should go upstream to CGEN sources, not here. Parsing logic is sprawling and brittle by construction; some error strings are intentionally dummy internal values like `"not zero"`; macro expansion is simplistic and realloc-based; `parse_mep_align` contains unreachable code after a `break`; `parse_cdisp10` behavior depends on `MEP_CPU`/ELF flags visible only via external state.
- Study notes: the highest-signal areas are operand parsing and relocation handling, not the giant switch itself. If tracing a bug, follow: syntax regex match -> `parse_insn_normal` -> `mep_cgen_parse_operand` case -> relocation/alignment helper -> CGEN insert callback.
