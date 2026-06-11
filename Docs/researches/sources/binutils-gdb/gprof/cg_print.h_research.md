# Research: sources/binutils-gdb/gprof/cg_print.h

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/cg_print.h`
- Purpose: public declarations for call-graph presentation and ordering outputs.
- Important symbols/config: exports `print_time`, `cg_print`, `cg_print_index`, `cg_print_file_ordering`, `cg_print_function_ordering`.
- Dependencies/integration: bridge from analysis code to CLI/report driver code.
- Risks/study notes: header is thin; real semantics depend on prior execution of `cg_assemble` and the mutable global graph/report state accumulated elsewhere.
