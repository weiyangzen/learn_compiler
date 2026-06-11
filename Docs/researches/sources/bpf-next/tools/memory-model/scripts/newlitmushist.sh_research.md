# Research: sources/bpf-next/tools/memory-model/scripts/newlitmushist.sh

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/memory-model/scripts/newlitmushist.sh`
Incremental history updater that runs only new or modified litmus tests. It discovers already-run outputs, computes current eligible tests, finds brand-new tests via `sort ... | uniq -u`, separately detects source files newer than `.out`, merges both lists, then runs `runlitmushist.sh`. Integration role: cheaper alternative to full reinit. Risk: deletion is explicitly unsupported, and newer-than checks depend on filesystem mtimes.
