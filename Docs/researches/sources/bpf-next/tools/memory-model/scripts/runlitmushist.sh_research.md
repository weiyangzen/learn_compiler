# Research: sources/bpf-next/tools/memory-model/scripts/runlitmushist.sh

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/memory-model/scripts/runlitmushist.sh`
Parallel history runner reading litmus paths from stdin. It sources `hwfnseg.sh`, generates per-CPU shell workers containing `runtest()`, sorts tests by process count extracted from `^P[0-9]+(`, distributes them round-robin across `LKMM_JOBS`, waits, concatenates outputs, and emits a summary if any worker printed `!!!`. Integration role: throughput-oriented batch scheduler for history generation. Risks/study notes: requires bash (`for ((...))`), uses multiple code-generation stages (`awk | sh`), and failure detection is text-based rather than exit-code structured.
