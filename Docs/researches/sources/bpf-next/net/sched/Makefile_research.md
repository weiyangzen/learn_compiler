# Research: sources/bpf-next/net/sched/Makefile

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/sched/Makefile`
- Purpose: build manifest for `net/sched`, mapping `CONFIG_*` symbols to core tc objects, qdiscs, classifiers, ematches, and actions.
- Important symbols/configuration: unconditional core objects `sch_generic.o` and `sch_mq.o`; conditional inclusion of `sch_api.o`, `act_api.o`, classifier modules, and action modules such as `act_bpf.o`, `act_ct.o`, `act_gate.o`, `act_ctinfo.o`.
- Dependencies: driven directly by Kconfig symbols defined in `net/sched/Kconfig` and adjacent subsystem Kconfigs.
- Integration role: shows which object file implements which feature and whether it is built into the kernel or as a module.
- Risks: Kconfig/Makefile drift would surface as missing features or dead config options; module names in help text should align with these filenames.
- Study notes: for this subset, this file is the quickest map from `CONFIG_NET_ACT_*` or `CONFIG_NET_SCH_*` to source file.
