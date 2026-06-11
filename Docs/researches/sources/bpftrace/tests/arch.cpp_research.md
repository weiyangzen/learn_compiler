# Research: sources/bpftrace/tests/arch.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/tests/arch.cpp`
Parameterized architecture tests over supported machine types, checking register metadata, C definitions, return/program/stack pointer register mappings, and watchpoint mode validity. Depends on `arch/arch.h` and GTest typed tests. Integration role: guards per-architecture ABI metadata used for probe argument/register handling. Study note: failures here usually indicate broken target-specific register tables rather than generic logic.
