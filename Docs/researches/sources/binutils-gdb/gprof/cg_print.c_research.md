# Research: sources/binutils-gdb/gprof/cg_print.c

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/cg_print.c`
- Purpose: renders call-graph reports, index views, and heuristic function/file orderings derived from arc usage.
- Important symbols/config: `print_time`; main outputs `cg_print`, `cg_print_index`, `cg_print_function_ordering`, `cg_print_file_ordering`; internal sort/print helpers for parents, children, cycles, members, and greedy arc-based ordering.
- Dependencies/integration: consumes assembled graph state from `cg_arcs.c`, timing from `hist.h`, naming/path formatting from `utils.h`/`filenames.h`, and external blurb generators `bsd_callg_blurb`/`fsf_callg_blurb`.
- Risks/study notes: many routines sort by relinking live arc/member lists in place; the function-ordering heuristic uses hard-coded thresholds (`90%`, `99%`, top `1.25%`) and mutates `Sym` placement fields; there is an apparent allocation bug near the end of `cg_print_function_ordering` where arrays are reallocated before immediately freed, leaking the original buffers.
