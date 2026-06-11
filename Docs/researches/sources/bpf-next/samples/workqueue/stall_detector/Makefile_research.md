# Research: sources/bpf-next/samples/workqueue/stall_detector/Makefile

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/workqueue/stall_detector/Makefile`
- Purpose: declares the out-of-tree sample module build for `wq_stall.o`.
- Important configuration: `obj-m += wq_stall.o` makes it a loadable module under `make M=samples/workqueue/stall_detector modules`.
- Dependencies/integration: uses normal kbuild module flow.
- Risks/study notes: module intentionally triggers watchdog diagnostics; not a benign sample.
