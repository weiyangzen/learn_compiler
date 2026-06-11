# Research: sources/bpf-next/tools/perf/util/strfilter.h

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/strfilter.h`
- Purpose: public AST/data model and APIs for string filters.
- Important symbols/config: `struct strfilter_node` stores binary/unary tree links and operator/rule pointer; `struct strfilter` owns the root.
- Dependencies/integration: callers construct filters from rule strings, evaluate strings, combine filters, and free them through this interface.
- Risks/study notes: header docs say `strfilter__and` appends “at left of the root”, but implementation actually builds a new root with old filter on the left and new rule on the right.
