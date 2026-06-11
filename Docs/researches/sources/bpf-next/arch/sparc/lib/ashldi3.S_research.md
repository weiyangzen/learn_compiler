# Research: sources/bpf-next/arch/sparc/lib/ashldi3.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/ashldi3.S`
Implements `__ashldi3`, the libgcc-style 64-bit arithmetic left shift used by generated code. The routine splits behavior around shifts crossing 32 bits, building the high and low halves manually in `%o4/%o5` before returning. Integration is compiler runtime support; risk is only calling-convention correctness.
