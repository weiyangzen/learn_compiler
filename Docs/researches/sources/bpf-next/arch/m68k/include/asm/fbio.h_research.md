# Research: sources/bpf-next/arch/m68k/include/asm/fbio.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/fbio.h`
- Large SunOS-compatible framebuffer ioctl ABI header: framebuffer type enums, colormap/cursor/WID structs, ioctl numbers, and many mmap offsets for cg6/tcx/cg14/leo-style hardware.
- Integration role is userspace ABI compatibility and low-level fb driver interface. Dependency note: several referenced types/macros such as `struct fbcurpos` come from elsewhere, and the header also carries kernel-only 32-bit compat structs for translated ioctl handling.
