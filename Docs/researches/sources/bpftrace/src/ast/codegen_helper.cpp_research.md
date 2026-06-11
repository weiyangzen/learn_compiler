# Research: sources/bpftrace/src/ast/codegen_helper.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/codegen_helper.cpp`
Purpose: decide whether map key/value materialization needs an explicit allocation. Important logic: `needMapAllocation()` returns true for differing tuple/record layouts or any destination not already in BPF-accessible memory. Dependencies/integration: small but important policy helper for LLVM codegen correctness around aggregates and memory location expectations. Risks/study notes: logic is intentionally narrow; if new aggregate-like types are introduced, this function may need extension.
