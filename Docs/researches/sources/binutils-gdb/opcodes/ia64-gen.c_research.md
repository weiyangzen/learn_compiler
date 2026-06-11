# Research: sources/binutils-gdb/opcodes/ia64-gen.c

Source group: `group-000551-ed87c7765c39`
Grouped report: `Docs/researches/groups/group-000551-ed87c7765c39_research.md`

## `sources/binutils-gdb/opcodes/ia64-gen.c`
Purpose: generator that compacts maintainable IA-64 opcode/dependency sources into dense tables for the assembler/disassembler and dependency checker.

Important symbols/configuration:
- Core structures:
  - `main_entry`: unique base opcode keyed by name prefix + structural opcode identity.
  - `completer_entry`: DAG node for mnemonic suffixes and per-terminal dependency binding.
  - `disent` / `bittree`: intermediate reverse-decode state machine.
  - `rdep`, `iclass`, `opdep`, `deplist`: resource dependency model.
- Input loaders:
  - `load_insn_classes()` parses `ia64-ic.tbl`.
  - `load_depfile()` / `load_dependencies()` parse `ia64-raw.tbl`, `ia64-waw.tbl`, `ia64-war.tbl`.
- Matching logic:
  - `in_iclass()` is the critical classifier from concrete opcode rows to abstract instruction classes, with many hand-coded exceptions for `mov`, `br`, `probe`, `lfetch`, `cmp`, etc.
  - `insert_opcode_dependencies()` resolves resource hazards for each terminal opcode/completer combination.
- Table generation:
  - `collapse_redundant_completers()` canonicalizes shared completer DAGs.
  - `generate_disassembler()` builds and compacts a bit-driven decode automaton.
  - `print_*` functions emit C source for strings, dependencies, completers, main table, and disassembly tables.

Dependencies:
- Source opcode tables: `ia64-opc-*.c`.
- Instruction class/dependency text files: `ia64-ic.tbl`, `ia64-raw.tbl`, `ia64-waw.tbl`, `ia64-war.tbl`.
- `ia64-opc.h`, `libiberty`, `safe-ctype`, `getopt`, `libintl`.

Integration role:
- This is the bridge from editable declarative opcode lists into the compact runtime data structures declared in `ia64-asmtab.h` and used by opcode lookup/disassembly.

Risks:
- Large amounts of semantic knowledge are encoded as string tests in `in_iclass()` and specifier parsing; correctness depends on mnemonic naming conventions staying stable.
- `insert_deplist()` uses a fixed `char set[0x10000]`; dependency IDs are assumed to fit `unsigned short`.
- Some logic aborts on unexpected forms instead of recovering, appropriate for a generator but brittle to input evolution.
- Dynamic opcodes (`IA64_TYPE_DYN`) are excluded from the disassembler tree, so omissions there are intentional.

Study notes:
- The generator deduplicates at multiple levels: strings, dependency lists, completer subtrees, and decode subtrees.
- Pseudo-ops are preserved as opcode rows and influence aliasing/priority.
- `completer_index` is reversed before storage in `add_dis_table_ent()`, matching the walk format described in `ia64-asmtab.h`.
