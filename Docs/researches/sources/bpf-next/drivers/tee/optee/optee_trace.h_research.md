# Research: sources/bpf-next/drivers/tee/optee/optee_trace.h

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/optee/optee_trace.h`
- Purpose/integration: Tracepoint definitions around low-level secure monitor invocations for SMC transport debugging/perf analysis.
- Key symbols/risks/study notes: `TRACE_EVENT(optee_invoke_fn_begin/end)` snapshots the 8 input args and 4 SMCCC return registers; used only when `CREATE_TRACE_POINTS` is set in `smc_abi.c`. Safe but transport-specific; useful for reconstructing failing SMC exchanges without modifying the hot path.
