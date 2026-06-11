# Research: sources/binutils-gdb/opcodes/sparc-dis.c

Source group: `group-000577-7802139c5957`
Grouped report: `Docs/researches/groups/group-000577-7802139c5957_research.md`

## `sources/binutils-gdb/opcodes/sparc-dis.c`
Purpose: SPARC disassembler backend. It sorts and hashes the opcode table for faster lookup, decodes operands using SPARC-specific format chars, and annotates branches/data references in `disassemble_info`.

Important symbols/configuration:
- `sorted_opcodes`, `opcode_hash_table`, `HASH_INSN`, `build_hash_table`: runtime index over `sparc_opcodes` for faster decode than pure linear search.
- `compute_arch_mask`: maps BFD `mach` to active SPARC opcode architecture masks.
- `compare_opcodes`: ordering policy for overlapping encodings; prefers active-arch entries, more specific masks, then non-aliases and shorter arg strings.
- Field extract macros (`X_RD`, `X_RS1`, `X_SIMM`, `X_DISP22`, etc.) and `SEX`.
- `print_insn_sparc`: main entry; handles endianness, matching, operand rendering via `opcode->args`, branch metadata, and `sethi`+`add/or` symbolic comment reconstruction.
- `is_delayed_branch`: used when looking backward past delay slots for `sethi` pairing.

Dependencies/integration role:
- Uses `opcode/sparc.h` opcode metadata and helper decoders like `sparc_decode_membar`, `sparc_decode_asi`, `sparc_decode_prefetch`.
- Uses BFD byte-order helpers and `disassemble_info` callbacks.
- Supplies disassembly plus semantic metadata (`insn_type`, `target`, `branch_delay_insns`, `data_size`) to higher-level consumers.

Risks:
- Heavy static mutable state (`sorted_opcodes`, `opcode_hash_table`, `current_arch_mask`, `current_mach`) is not thread-safe.
- `compute_arch_mask` aborts on unknown `mach`.
- `compare_opcodes` mutates opcode table entries when it detects bad `match`/`lose` combinations, which is unusual for a decoder.
- Output correctness depends on the compact `args` mini-language; a bad format char or wrong table ordering can mis-render otherwise matched instructions.
- The “look back for `sethi`” annotation is heuristic and intentionally local.

Study notes:
- Read `compare_opcodes` before `print_insn_sparc`; ordering explains why ambiguous encodings print the chosen mnemonic.
- The operand-format switch in `print_insn_sparc` is the real rendering spec for `sparc_opcode.args`.
- The delayed-branch-aware `sethi` reconstruction is a notable integration detail: this backend is not just decoding bits, it also tries to recover symbolic address intent.
