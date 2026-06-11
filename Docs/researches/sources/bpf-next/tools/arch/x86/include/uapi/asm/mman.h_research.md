# Research: sources/bpf-next/tools/arch/x86/include/uapi/asm/mman.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/mman.h`
- Tiny UAPI fixup that defines `MAP_32BIT` and then includes `uapi/asm-generic/mman.h`.
- Integration role is making x86-specific mmap constants available to tools. Risk is minimal; this is a thin compatibility shim.
