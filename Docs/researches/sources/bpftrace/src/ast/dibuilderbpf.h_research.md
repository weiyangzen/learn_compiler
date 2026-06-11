# Research: sources/bpftrace/src/ast/dibuilderbpf.h

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/dibuilderbpf.h`
Purpose: declaration of the BPF-specific debug info builder. Important symbols: subclass `DIBuilderBPF`, public constructors/helpers mirroring the `.cpp`, cached primitive type slots, and `file` handle. Dependencies/integration: imports LLVM DI headers and bpf map enums; consumed by codegen components needing debug/BTF metadata emission. Risks/study notes: header directly depends on LLVM, unlike `async_event_types.h`; this keeps debug generation isolated but increases rebuild surface when LLVM APIs change.
