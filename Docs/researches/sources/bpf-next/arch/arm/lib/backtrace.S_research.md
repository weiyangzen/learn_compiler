# Research: sources/bpf-next/arch/arm/lib/backtrace.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/backtrace.S`
GCC/original ARM frame-pointer backtrace implementation for `c_backtrace`. It computes the PC-prefetch offset dynamically, understands the classic APCS frame layout with saved `fp/sp/lr/pc`, dumps frames and saved-register blocks by pattern-matching prologues, and guards frame reads with exception-table entries. Integration is the non-EABI-unwind fallback diagnostic path; risk is tight coupling to compiler-generated prologues and frame-pointer availability.
