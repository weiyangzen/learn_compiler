# Research: sources/bpf-next/tools/sched_ext/Kconfig

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/Kconfig`
This is a documentation-style kernel config fragment listing required or strongly recommended options for building/running `sched_ext` examples and tests. It mandates BPF, BTF, JIT, `CONFIG_SCHED_CLASS_EXT`, debug/scheduler features, tracing/probing support, and runtime access to kernel config/headers; some entries are architecture- or scheduler-specific. Its integration role is environmental: it describes the expected kernel feature surface for the rest of `tools/sched_ext`. Risk: it is not executable validation, so divergence between this list and actual code requirements can go unnoticed.
