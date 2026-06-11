# Research: sources/bpf-next/tools/perf/util/sort.h

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/sort.h`
- Purpose: public interface for the sorting subsystem used by perf report/top/diff style consumers.
- Important symbols/config: exposes globals like `parent_regex`, `sort_order`, `field_order`, `parent_pattern`, `sort__mode`, `chk_double_cl`; declares `enum sort_mode`, `enum sort_type`, and `struct sort_entry`.
- Dependencies/integration: includes `hist.h` because sort hooks operate on `struct hist_entry`; consumers call `setup_sorting()`, `reset_output_field()`, `sort_dimension__add()`, `output_field_add()`, and helper comparators like `_sort__sym_cmp()`.
- Risks/study notes: `enum sort_type` ordering must stay aligned with the dimension arrays in `sort.c`, especially the branch/memory offset markers `__SORT_BRANCH_STACK` and `__SORT_MEMORY_MODE`.
