# Research: sources/binutils-gdb/gas/config/loongarch-lex.h

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/loongarch-lex.h`
- Purpose: public interface for the LoongArch lexer/parser entrypoints used by other GAS code.
- Important symbols/configuration: `yy_scan_string`, `yy_delete_buffer`, `get_internal_label`, and `loongarch_parse_expr`. `loongarch_parse_expr` exposes relocation-stack and immediate-value outputs, so it is the key expression parsing API.
- Dependencies: relies on external GAS types not declared here, notably `expressionS`, `reloc_info`, `offsetT`, and Flex’s `yy_buffer_state`.
- Integration role: bridges generic assembler code and the LoongArch-specific lexical/parser implementation.
- Risks/study notes: this header is not self-contained; consumers must already include definitions for GAS expression and relocation types. That tight coupling is typical in GAS but fragile for reuse/testing.
