# Research: sources/binutils-gdb/sim/igen/gen-idecode.h

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/gen-idecode.h`
- Purpose: public interface for idecode code emission.
- Important symbols: declarations for `print_idecode_issue_function_header`, `print_idecode_globals`, `print_idecode_lookups`, `print_idecode_body`, and `print_idecode_validate`.
- Dependencies/config: exposes `lf`, `gen_entry`, `cache_entry`, `insn_entry`, and `insn_opcodes` types from other generator/parser headers.
- Integration role: included by `igen.c` and `gen-semantics.c` so decode generation and semantic validation share the same entry points.
- Risks/study notes: the header is thin; the key detail is that validation is treated as part of decode, not semantic execution alone.
