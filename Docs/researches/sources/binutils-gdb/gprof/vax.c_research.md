# Research: sources/binutils-gdb/gprof/vax.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/vax.c`
Purpose: VAX static call scanner, including direct and indirect call detection.

Important symbols: opcode/mode decoding helpers (`vax_operandmode`, `vax_operandlength`, `vax_offset`) and `vax_find_call`, which parses `calls` instructions, resolves relative destinations, and maps indirect calls to a synthetic child symbol.

Dependencies/integration: deeper instruction decoding than other arch files; still feeds the same `arc_add`/`sym_lookup`/`hist_check_address` pipeline.

Risks/study notes: instruction parsing is byte-accurate and easy to get wrong; the code defensively treats many cases as “botched” and falls back to advancing by one byte.
