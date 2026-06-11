# Research: sources/bpf-next/samples/fprobe/fprobe_example.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/fprobe/fprobe_example.c`
- Purpose: sample module showing entry/exit tracing of selected functions with `fprobe`.
- Key symbols: module params `symbol`, `nosymbol`, `stackdump`, and `use_trace`; `sample_entry_handler()` and `sample_exit_handler()` log call/return sites and optionally dump a backtrace; init supports wildcard registration, single symbol, or comma-separated symbols.
- Dependencies/integration: uses `register_fprobe()`, `register_fprobe_syms()`, `unregister_fprobe()`, `stack_trace_save()`, and `trace_printk()`/`pr_info()`.
- Risks/study notes: `nhit` counts both entry and exit callbacks; wildcard path defers to filter-based fprobe semantics, while comma-separated mode reparses the mutable `symbol` string; `trace_printk()` path is explicitly debug-only.
