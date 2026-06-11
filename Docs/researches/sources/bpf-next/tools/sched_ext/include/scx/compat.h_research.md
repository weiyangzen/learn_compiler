# Research: sources/bpf-next/tools/sched_ext/include/scx/compat.h

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/include/scx/compat.h`
Userspace compatibility layer built on runtime BTF inspection of vmlinux. It lazily loads kernel BTF, reads enum values and struct fields by name, checks ksym presence, exposes flag macros, reads `/sys/kernel/sched_ext/hotplug_seq`, and defines the `SCX_OPS_OPEN/LOAD/ATTACH` macros that adapt skeleton loading/attachment to kernel capabilities. Integration role is crucial for making one userspace control binary work across kernel revisions and libbpf versions. Risks: runtime reflection failures are fatal through `SCX_BUG_ON`, and compatibility depends on stable type/member names in BTF.
