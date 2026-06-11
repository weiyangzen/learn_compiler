# Research: sources/binutils-gdb/opcodes/m32r-asm.c

Source group: `group-000560-d86ebf2ba4b3`
Grouped report: `Docs/researches/groups/group-000560-d86ebf2ba4b3_research.md`

## `sources/binutils-gdb/opcodes/m32r-asm.c`
Purpose: generated M32R assembler-side parser for CGEN. It turns assembly text into `CGEN_FIELDS`, then hands those fields to the insertion layer.

Important symbols/configuration: `parse_hash`, `parse_hi16`, `parse_slo16`, and `parse_ulo16` implement M32R-specific operand syntax such as `#`, `high(...)`, `shigh(...)`, `low(...)`, and `sda(...)`. `m32r_cgen_parse_operand` is the central operand switch. `m32r_cgen_build_insn_regex` builds mnemonic/syntax regexes used as a lexical prefilter. `parse_insn_normal` walks the syntax string, and `m32r_cgen_assemble_insn` does lookup, parse, insert, and error selection.

Dependencies: generic CGEN parsing helpers (`cgen_parse_keyword`, `cgen_parse_address`, signed/unsigned integer parsing), BFD relocation enums like `BFD_RELOC_M32R_HI16_ULO`, keyword tables from `m32r-desc.c`, regex support, and insertion handlers from `m32r-ibld.c`.

Integration role: this is the assembler front door after opcode tables are initialized by `m32r_cgen_init_asm`. It relies on hash/regex filtering from the opcode tables, fills `CGEN_FIELDS`, and delegates encoding to `CGEN_INSERT_FN`.

Risks: parsing logic is duplicated across generated tables and switches, so enum/table drift would be fatal. `parse_insn_normal` assumes mnemonic-first syntax and mostly GAS-like whitespace behavior. Several error paths use static buffers, so they are not thread-safe. High/low relocation helpers only rewrite literal numeric results; symbolic relocations stay deferred.

Study notes: the PC-relative and relocation-aware behavior is not in this file; this file mostly recognizes syntax and queues address parsing. The Turkish-locale-safe mnemonic regex logic is deliberate: it emits explicit `[aA]`-style classes instead of using case-insensitive regex flags.
