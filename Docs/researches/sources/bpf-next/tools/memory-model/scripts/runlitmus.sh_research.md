# Research: sources/bpf-next/tools/memory-model/scripts/runlitmus.sh

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/memory-model/scripts/runlitmus.sh`
Single-test executor for LKMM or translated hardware runs. LKMM path writes herd options and executes `herd7` under `/usr/bin/time` and optional `timeout`; hardware path requires an existing/simple test, generates a mapping/theme (`gen_theme7`, `jingle7`), emits translated assembly litmus, and runs herd7 with `-unroll 0`. Integration role: low-level execution engine under `checklitmus` and history scripts. Risks: behavior changes if `LKMM_HW_MAP_FILE` is set and `.out` already exists, simple-test filtering intentionally skips locking/RCU/SRCU cases, and output naming/side effects are environment-sensitive.
