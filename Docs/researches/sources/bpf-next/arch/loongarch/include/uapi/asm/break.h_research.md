# Research: sources/bpf-next/arch/loongarch/include/uapi/asm/break.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/uapi/asm/break.h`
- Purpose/keys: enumerates software break codes used by BUG, kprobes, uprobes, debugger breakpoints, and arithmetic traps.
- Deps/role: shared instruction-encoding ABI across kernel, debuggers, and probe machinery.
- Risks/notes: code values must remain stable for tooling and trap handlers.
