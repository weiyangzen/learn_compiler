# Research: sources/binutils-gdb/opcodes/frv-asm.c

Source group: `group-000544-6fa8ac7e5112`
Grouped report: `Docs/researches/groups/group-000544-6fa8ac7e5112_research.md`

## `sources/binutils-gdb/opcodes/frv-asm.c`
- Purpose: generated FR-V assembler interface for CGEN. Unlike the FR30 files, this is text-to-binary assembly glue, with substantial target-specific parsing for relocations and operand syntax.
- Important symbols/config: `frv_cgen_parse_operand`, `frv_cgen_init_asm`, `frv_cgen_build_insn_regex`, `parse_insn_normal`, and `frv_cgen_assemble_insn`. Custom helpers include `parse_symbolic_address`, relocation annotation parsers (`parse_ldd_annotation`, `parse_call_annotation`, `parse_ld_annotation`), immediate parsers (`parse_ulo16`, `parse_uslo16`, `parse_uhi16`, `parse_d12/s12/u12`), and register validators.
- Key behavior: this file recognizes FR-V-specific annotated operands like `%lo(...)`, `%gprel12(...)`, `%tlsdesc(...)`, `%gettlsoff(...)`, and `spr[...]`. It also enforces structural constraints such as even-numbered registers for double-width operands and required trailing `@` in some annotated load/call syntaxes.
- Dependencies: includes `frv-desc.h`, `frv-opc.h`, BFD relocation constants, `xregex.h`, `safe-ctype.h`, and generic CGEN parse helpers (`cgen_parse_address`, `cgen_parse_keyword`, `cgen_parse_signed_integer`, etc.).
- Integration role: this is the FR-V assembler-side counterpart to the FR30 disassembler/build files. It hashes candidate instructions, filters with a generated regex, parses operands into `CGEN_FIELDS`, then calls `CGEN_INSERT_FN` to emit encoded instruction bytes while queuing relocs through CGEN callbacks.
- Risks: many relocation parsers are repetitive string-prefix state machines, so generator or ABI changes to relocation names can create subtle parse drift. Error reporting uses static buffers in several paths, so it is not thread-safe. Regex-based prefiltering is only lexical; real correctness still depends on later operand parsing and insertion checks.
- Study notes: this file is useful as a reference for how CGEN targets embed nontrivial relocation syntax into otherwise generic assembler glue. The high-level assembly path is `lookup hashed insns -> regex precheck -> parse syntax/operands -> insert bits -> return chosen opcode`.
