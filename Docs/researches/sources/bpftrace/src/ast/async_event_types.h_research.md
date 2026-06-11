# Research: sources/bpftrace/src/ast/async_event_types.h

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/async_event_types.h`
Purpose: define packed async event payload structs shared with codegen/runtime. Important symbols: `Print`, `PrintNonMap`, `MapEvent`, `Time`, `Strftime`, `Buf`, `RuntimeError`, `CgroupPath`, `SkbOutput`, `Exit`, `Join`; each exposes `asLLVMType(...)`. Dependencies/integration: binary layout contract for async actions/events while avoiding direct LLVM header dependency in AOT-sensitive code. Risks/study notes: uses zero-length arrays and `__attribute__((packed))`, so portability/compiler assumptions matter; any field reorder/size change is ABI-sensitive.
