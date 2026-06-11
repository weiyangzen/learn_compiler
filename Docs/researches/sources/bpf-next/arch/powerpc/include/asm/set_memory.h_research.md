# Research: sources/bpf-next/arch/powerpc/include/asm/set_memory.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/set_memory.h`
- Thin API wrapper for changing page attributes on kernel memory.
- It defines action codes (`SET_MEMORY_RO`, `RW`, `NX`, `X`, `NP`, `P`, `ROX`), the backend entry point `change_memory_attr()`, and typed inline wrappers like `set_memory_ro()` and `set_memory_x()`.
- Integration role is architecture-specific implementation behind generic callers that need to toggle writability/executability/presence.
- Risks/study notes: this header exposes action integers directly, so backend and callers must stay synchronized; all wrappers are `__must_check`, signaling that failure handling matters.
