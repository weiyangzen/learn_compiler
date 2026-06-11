# Research: sources/bpf-next/kernel/trace/trace_probe_tmpl.h

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_probe_tmpl.h`
Purpose: inline interpreter template for executing `fetch_insn` programs produced by probe parsers.

Important symbols/configuration: `fetch_store_raw()`, `fetch_apply_bitfield()`, `process_common_fetch_insn()`, `process_fetch_insn_bottom()`, `__get_data_size()`, and `store_trace_args()`. The staged execution model matches `fetch_op`: load -> deref -> store -> bitfield modify -> array loop.

Dependencies/integration: requires callsite-specific `process_fetch_insn()` plus memory/string primitives declared in this template and usually defined via `trace_probe_kernel.h` and frontend-specific code. Consumes `struct trace_probe` / `probe_arg` layouts from `trace_probe.h`.

Risks: array/string looping is subtle: `FETCH_OP_LP_ARRAY` reuses stage-2/3 state and updates `data_loc` via `update_data_loc()`. Any mismatch between parser-emitted op sequences and this executor returns `-EILSEQ`. Faults from `probe_mem_read*()` are mostly propagated but some store paths ignore copy return values.

Study notes: if generated probe behavior is unclear, inspect emitted ops against `process_fetch_insn_bottom()`. This is the actual semantics.
