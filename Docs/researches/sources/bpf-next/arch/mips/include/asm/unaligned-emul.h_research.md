# Research: sources/bpf-next/arch/mips/include/asm/unaligned-emul.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/unaligned-emul.h`
- Macro library for emulating unaligned loads/stores in kernel or user address spaces with endian-aware inline asm and fault fixups.
- Important symbols: `LoadHW/W/WU/DW`, `StoreHW/W/DW` families, big- vs little-endian implementations, and fallbacks for CPUs lacking `lwl/lwr/ldl/ldr` or `swl/swr/sdl/sdr`.
- Risks/study notes: this is extremely subtle: endianness, CPU capability, and exception-table coverage all affect correctness; these macros underpin trap emulation paths and must preserve sign/zero extension semantics.
