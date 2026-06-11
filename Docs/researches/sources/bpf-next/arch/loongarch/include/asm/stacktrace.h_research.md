# Research: sources/bpf-next/arch/loongarch/include/asm/stacktrace.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/stacktrace.h`
- Purpose/keys: stack classification structs, `get_stack_info()` API, `on_thread_stack()`, and `prepare_frametrace()` inline asm that snapshots GPRs/CSRs into `pt_regs`.
- Deps/role: used by unwinder, stack dumping, and tracing/debug infrastructure.
- Risks/notes: `prepare_frametrace()` is register/offset sensitive and uses `pcaddi` tricks; any pt_regs layout drift would silently corrupt trace capture.
