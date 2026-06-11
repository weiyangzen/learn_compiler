# Research: sources/bpf-next/lib/dhry_run.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/dhry_run.c`
- Purpose: loadable module frontend that triggers the Dhrystone benchmark via module parameters.
- Important symbols: module params `run` and `iterations`, `dhry_benchmark()`, custom param setter `dhry_run_set()`, and `module_init(dhry_init)`.
- Dependencies/configuration: uses kernel module APIs, SMP CPU pinning helpers (`get_cpu`/`put_cpu`), and `DHRY_VAX` for DMIPS scaling.
- Integration role: when `run` is set, it executes `dhry()`, auto-scales iteration count until runtime is long enough unless `iterations` is provided, and prints per-CPU Dhrystone/sec and DMIPS.
- Risks/study notes: the benchmark runs on the current CPU with preemption disabled via `get_cpu()`, so the result is per-CPU and intentionally local rather than system-wide.
