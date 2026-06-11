# Research: sources/binutils-gdb/opcodes/i386-gen.c

Source group: `group-000548-bf40d527202e`
Grouped report: `Docs/researches/groups/group-000548-bf40d527202e_research.md`

## `sources/binutils-gdb/opcodes/i386-gen.c`
Build-time generator for x86 opcode metadata. It parses opcode/register table input, expands ISA/template syntax, validates enum/bitfield layout against `i386-opc.h`, and emits generated headers such as `i386-init.h`, `i386-tbl.h`, and `i386-mnem.h`.

Important symbols/configuration:
- `isa_dependencies[]`: declarative direct dependency graph for ISA names, CPU families, and feature aliases (`LM` normalized to `64`, auxiliary entries like `586:nofpu` supported).
- `cpu_flags[]`, `opcode_modifiers[]`, `operand_types[]`: string-to-bitfield lookup tables keyed by enum positions from `i386-opc.h`; later `qsort`ed by `position`, so emitted bit layouts are enum-order-sensitive.
- `isa_reverse_deps[CpuMax][CpuMax]`: reverse dependency matrix populated while expanding ISA dependencies; used to generate `CPU_ANY_*_FLAGS`.
- Template machinery: `template`, `template_param`, `template_instance`, `template_arg`, with `parse_template`, `expand_template`, `expand_templates` implementing a small macro system over mnemonics/operand specs.
- Core emitters: `process_i386_cpu_flag`, `process_i386_opcode_modifier`, `process_i386_operand_type`, `output_i386_opcode`, `process_i386_initializers`, `process_i386_opcodes`, `process_i386_registers`.
- `main()`: enforces structural invariants with `static_assert` and runtime checks (`CpuMax`, `Opcode_Modifier_Num`, `OTNum` alignment), then generates all outputs.

Dependencies and integration role:
- Includes GNU binutils/libiberty pieces: `libiberty.h`, `hashtab.h`, `safe-ctype.h`, `getopt.h`, plus `i386-opc.h` for enum/bitfield contracts.
- Consumes opcode data from `stdin` while pretending filename `i386-opc.tbl`; consumes register data from `i386-reg.tbl`; writes generated headers consumed by the opcodes library/assembler tables.
- Mnemonic storage is compacted via suffix-sharing logic in `mnemonic_cmp` and `i386_mnemonics` offset defines.

Risks:
- Parsing is stringly and mutation-heavy (`next_field` null-terminates in-place); malformed table syntax fails hard or may `abort()`.
- Fixed `buf[2048]` and manual line continuation handling can truncate unusually long table rows.
- Global mutable state (`active_cpu_flags`, `active_isstring`, static `is_avx`) makes logic non-reentrant and harder to reason about.
- Enum order/layout drift in `i386-opc.h` will silently corrupt generated bit patterns unless caught by the explicit assertions/checks.
- `process_i386_opcode_modifier` derives semantics like EVEX-ness, broadcast size, and `NoEgpr`; subtle encoding-policy changes require generator changes, not just table edits.
- Special cases matter: `Cpu64` is treated as a mode dependency rather than an ISA macro, POPCNT reverse deps are cleared, x87 reverse deps are manually patched, and APX/AMX combined-mask handling has bespoke logic.

Study notes:
- Opcode rows are parsed as `name, base[/ext], cpu_flags, modifiers, { operands... }`.
- Prefix bytes (`66`, `F2`, `F3`) and `0F` opcode spaces are normalized out of raw opcode bytes into modifier fields.
- Memory operands with `BaseIndex` get implicit displacement types during opcode-stage operand processing, gated by active CPU mode/MPX state.
- Template definitions/purges use `<...>` syntax and can rewrite both mnemonic suffixes and operand/modifier fields.
