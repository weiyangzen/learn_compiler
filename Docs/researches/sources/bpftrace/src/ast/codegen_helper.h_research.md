# Research: sources/bpftrace/src/ast/codegen_helper.h

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/codegen_helper.h`
Purpose: inline helpers for memory/codegen decisions on `SizedType`. Important symbols: `needMemcpy`, `shouldBeInBpfMemoryAlready`, `inBpfMemory`, `find_addrspace_stack`, and `needMapAllocation` declaration. Dependencies/integration: used by codegen to choose memcpy vs direct load/store and address spaces for strings, buffers, tuples, records, timestamps, MAC addresses, cgroup paths, etc. Risks/study notes: policy is encoded as type predicates, so a newly added internal/runtime type can silently miscompile if not added here.
