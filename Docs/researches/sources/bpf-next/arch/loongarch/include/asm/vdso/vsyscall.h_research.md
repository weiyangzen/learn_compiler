# Research: sources/bpf-next/arch/loongarch/include/asm/vdso/vsyscall.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/vdso/vsyscall.h`
- Purpose/keys: thin wrapper pulling in generic VDSO vsyscall helpers after including datapage definitions.
- Deps/role: arch glue only.
- Risks/notes: ordering comment matters for macro visibility.
