# Research: sources/bcc/tools/runqlen.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/runqlen.py`
Purpose: samples scheduler run-queue length via perf events, producing either linear histograms or occupancy summaries, optionally per CPU. Important symbols: `check_runnable_weight_field()`, partial `cfs_rq_partial` struct declaration, histogram `dist`, and direct traversal `task->se.cfs_rq->nr_running`. Dependencies/integration: uses perf-event sampling (`CPU_CLOCK`), runtime BPF compile probe to decide whether `runnable_weight` padding must exist, and `utils.get_online_cpus()` for `MAX_CPUS`. Risks/study notes: this is explicitly tied to internal scheduler struct layout and needs ongoing kernel maintenance; it subtracts the current running task so slot 0 means idle; occupancy mode interprets nonzero queue length as “queued.”
