# Research: sources/bpf-next/tools/arch/xtensa/include/uapi/asm/mman.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/xtensa/include/uapi/asm/mman.h`
- Defines a tools-side set of Xtensa `mmap`/`madvise`/`prot` constants, including placeholders for values missing in native Xtensa UAPI (`MADV_HWPOISON`, `MAP_32BIT`, `MAP_UNINITIALIZED`, etc.).
- Integration role is explicitly “fix it for perf” compatibility. Risk is that some zero-valued or synthetic definitions are compatibility stand-ins, not necessarily full kernel-behavior representations.
