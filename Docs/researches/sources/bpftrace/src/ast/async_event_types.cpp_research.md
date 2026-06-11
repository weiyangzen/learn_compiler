# Research: sources/bpftrace/src/ast/async_event_types.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/async_event_types.cpp`
Purpose: map packed async event payload structs to LLVM field-type vectors. Important behavior: each `asLLVMType()` mirrors the corresponding struct layout in the header, including variable-length trailing arrays for print/join/buffer events. Dependencies/integration: used by LLVM IR generation for perf/ring-buffer style async events. Risks/study notes: header and `.cpp` must stay exactly aligned; comments explicitly call this out because layout mismatches become runtime ABI bugs.
