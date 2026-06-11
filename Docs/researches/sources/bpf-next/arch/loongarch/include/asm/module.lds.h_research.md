# Research: sources/bpf-next/arch/loongarch/include/asm/module.lds.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/module.lds.h`
- Purpose/keys: linker-script fragment reserving `.got`, `.plt`, `.plt.idx`, and `.ftrace_trampoline` output sections with byte placeholders.
- Deps/role: consumed by module linking to ensure arch-private sections exist even when initially empty.
- Risks/notes: tiny but ABI-relevant; section names must stay aligned with module loader expectations.
