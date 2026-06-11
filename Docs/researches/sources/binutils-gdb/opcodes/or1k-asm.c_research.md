# Research: sources/binutils-gdb/opcodes/or1k-asm.c

Source group: `group-000571-f6d3713cca41`
Grouped report: `Docs/researches/groups/group-000571-f6d3713cca41_research.md`

## `sources/binutils-gdb/opcodes/or1k-asm.c`
- Purpose: Generated OpenRISC 1000 assembler frontend for CGEN-based instruction parsing, operand decoding, regex prefiltering, and instruction assembly selection.
- Important symbols/configuration:
  - Custom operand parsers:
    - `parse_disp26`, `parse_disp21` handle relocation-qualified branch/page displacements such as `plt(...)`, `got(...)`, `tlsgd(...)`.
    - `parse_imm16` and wrappers parse signed/unsigned 16-bit immediates plus split-store forms and many relocation classes.
    - `parse_regpair` validates two-register pair syntax and encodes it compactly.
  - Relocation model:
    - `enum or1k_rclass`, `enum or1k_rtype`.
    - `or1k_imm16_relocs` maps class/type to BFD relocation codes.
    - `parse_reloc` recognizes textual relocation prefixes.
  - `or1k_cgen_parse_operand` is the main operand-dispatch switch for generated field indices.
  - `or1k_cgen_build_insn_regex` compiles a case-tolerant regex per instruction syntax to cheaply reject non-matching text before full parse.
  - `parse_insn_normal` walks CGEN syntax elements and invokes operand parsers.
  - `or1k_cgen_assemble_insn` is the public assembly entry point that iterates hashed candidate instructions, parses, inserts bits, and returns the selected `CGEN_INSN`.
- Dependencies:
  - CGEN-generated descriptors and helpers: `or1k-desc.h`, `or1k-opc.h`, `CGEN_*` APIs.
  - BFD relocation enums and generic parse helpers like `cgen_parse_address`, `cgen_parse_keyword`, `cgen_parse_signed_integer`.
  - `xregex.h`, `safe-ctype.h`, `libiberty.h`, `opintl.h`.
- Integration role:
  - Runtime assembler-side companion to CGEN instruction tables.
  - Encodes architectural syntax and relocation policy that generic CGEN tables alone cannot express cleanly.
- Risks:
  - Generated file: local fixes can be overwritten unless upstream generator/templates are updated.
  - `parse_imm16` casts between `long *` and unsigned field pointers; this relies on compatible sizes/representations on supported hosts.
  - Regex construction uses a fixed stack buffer and assumes generated syntax stays within `CGEN_MAX_RX_ELEMENTS`.
  - Error strings are a mix of translated and plain literals; user-facing consistency depends on generator/manual code paths.
- Study notes:
  - The file is split between hand-inserted custom operand logic and standard CGEN scaffolding.
  - Relocation parsing is the most architecture-specific part; the rest is mostly CGEN dispatch plumbing.
  - `CGEN_VERBOSE_ASSEMBLER_ERRORS` is enabled, so failed matches preferentially report precise parse/insert failures rather than generic “bad instruction”.
