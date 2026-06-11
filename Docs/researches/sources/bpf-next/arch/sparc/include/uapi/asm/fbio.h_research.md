# Research: sources/bpf-next/arch/sparc/include/uapi/asm/fbio.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/fbio.h`
Purpose: large Sun framebuffer compatibility UAPI. Important symbols: framebuffer type IDs, `fbtype`/`fbcmap`/`fbgattr`/cursor/WID/CLUT structs, many ioctls, and mmap offsets for cg14/leo devices. Integration/risk/study: this is a packed compatibility surface with `__user` pointers and legacy device-specific commands; structure layout and ioctl numbers are the main compatibility risk.
