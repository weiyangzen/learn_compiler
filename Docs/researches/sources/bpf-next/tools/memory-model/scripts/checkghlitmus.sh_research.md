# Research: sources/bpf-next/tools/memory-model/scripts/checkghlitmus.sh

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/memory-model/scripts/checkghlitmus.sh`
Purpose: incremental LKMM/hardware litmus-history runner against the external `paulmckrcu/litmus` repo. It sources `parseargs.sh` and `hwfnseg.sh`, clones/updates directory structure, computes previously judged tests vs current eligible C litmus tests (`mselect7 -arch C`, `grep '^ \* Result:'`, `grep -L "^P${LKMM_PROCS}"`), runs missing cases via `runlitmushist.sh`, then re-judges all short-result tests with `judgelitmus.sh`. Integration role: high-level “sync GitHub litmus corpus and fill in missing outputs” entrypoint. Risks/study notes: relies on shell-generated command streams (`sed ... | sh`), external tools (`git`, `mselect7`, `grep`, herd toolchain), and assumes `.out` contents encode process-count lines and stable `Observation`/`Result:` formats.
