# Research: sources/bpf-next/samples/hw_breakpoint/data_breakpoint.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/hw_breakpoint/data_breakpoint.c`
- Purpose: module that installs a wide hardware write breakpoint on a chosen kernel symbol and dumps a stack on writes.
- Key symbols: module param `ksym`; `hw_break_module_init()` resolves the symbol with `__symbol_get()`, fills `perf_event_attr` via `hw_breakpoint_init()`, and calls `register_wide_hw_breakpoint()`.
- Dependencies/integration: built on perf event and hw breakpoint infrastructure; breakpoint handler receives `perf_event`, `perf_sample_data`, and `pt_regs`.
- Risks/study notes: hardcodes `HW_BREAKPOINT_LEN_4`, so it assumes a 4-byte watched object; monitoring a symbol with incompatible size/alignment would be misleading.
