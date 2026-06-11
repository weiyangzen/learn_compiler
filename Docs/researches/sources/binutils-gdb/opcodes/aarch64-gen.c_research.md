# Research: sources/binutils-gdb/opcodes/aarch64-gen.c

Source group: `group-000532-1dc92facfdbb`
Grouped report: `Docs/researches/groups/group-000532-1dc92facfdbb_research.md`

## `sources/binutils-gdb/opcodes/aarch64-gen.c`
- Purpose: generator for derived AArch64 opcode support code. It validates opcode table metadata, builds a decoding decision tree, computes alias-preference chains, emits operand tables plus inserter/extractor dispatchers, and emits stable opcode-index enums/mappings.
- Important symbols/configuration: `opcode_node` models opcode entries during generation; `bittree` is the decode tree; `read_table` validates operand/qualifier consistency; `divide_table*` builds the decision tree; `find_alias_opcode` and `create_alias_info` compute alias chains; `operands[]` is macro-expanded from `AARCH64_OPERANDS`; `print_*` routines emit generated C; `main` supports `--gen-opc`, `--gen-asm`, `--gen-dis`, and `--gen-idx`.
- Dependencies: consumes compile-time tables from `aarch64-tbl.h` and `opcode/aarch64.h`, plus libiberty/getopt support. It assumes opcode flag helpers/macros like `alias_opcode_p`, `opcode_has_alias`, `opcode_priority`, and `AARCH64_OPERANDS` are already defined by included table headers.
- Integration role: this is the source of generated files such as the disassembler lookup/alias code and operand metadata/dispatch tables. The handwritten disassembler depends on those generated outputs for fast opcode selection and table-driven operand routing.
- Risks: generation logic mutates temporary masks while partitioning nodes, assumes a mostly single-table world despite limited multi-table scaffolding, hard-codes a 30-bit real index plus 2-bit table ID, and treats more than 32 alias candidates as impossible. The decision tree intentionally over-approximates and must be followed by runtime mask/constraint validation.
- Study notes: the most important design split is “real opcode decode tree first, alias handling second.” Also note that inserter/extractor dispatch generation deduplicates operand kinds by shared function name, which explains why many runtime operand enums funnel into the same `aarch64_ext_*` routine.
