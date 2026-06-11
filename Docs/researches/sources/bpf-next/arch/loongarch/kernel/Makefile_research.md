# Research: sources/bpf-next/arch/loongarch/kernel/Makefile

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/kernel/Makefile`
- Purpose/keys: lists core kernel objects, config-conditional objects, unwinder variants, tracing/perf/probes pieces, and per-file sanitizer/ftrace warning flags.
- Deps/role: build integration map for the LoongArch kernel subtree; also emits `vmlinux.lds`.
- Risks/notes: object ordering matters for init and arch linkage; several files explicitly remove ftrace/KASAN instrumentation, signalling sensitive low-level code.
