# Research: sources/bpf-next/arch/loongarch/include/asm/orc_types.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/orc_types.h`
- Purpose/keys: declares ORC register/type enums and the packed `struct orc_entry` describing stack unwinding state (`sp_offset`, `fp_offset`, `ra_offset`, base regs, type, signal).
- Deps/role: consumed by objtool/ORC generation and runtime unwinder.
- Risks/notes: field packing is ABI-sensitive; even small layout changes require coordinated toolchain/runtime updates.
