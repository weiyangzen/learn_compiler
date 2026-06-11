# Research: sources/bpf-next/arch/powerpc/include/asm/io-defs.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/io-defs.h`
- Purpose: macro list used to generate PCI/PIO accessor declarations and wrappers.
- Important symbols: repeated `DEF_PCI_AC_RET` / `DEF_PCI_AC_NORET` invocations for `inb/inw/inl/outb/.../outsl`.
- Dependencies/integration: included multiple times by `io.h` with different macro definitions to emit struct fields and inline wrappers.
- Risks/study notes: pure metaprogramming header; any accessor set change must stay synchronized across its include sites.
