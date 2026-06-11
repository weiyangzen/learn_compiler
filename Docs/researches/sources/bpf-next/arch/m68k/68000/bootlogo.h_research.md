# Research: sources/bpf-next/arch/m68k/68000/bootlogo.h

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/68000/bootlogo.h`
- Purpose: embeds a 160x160 monochrome/paletted boot logo bitmap for 68000-class platforms that enable early LCD setup.
- Important symbols: `bootlogo_width`, `bootlogo_height`, and `bootlogo_bits[]`; `bootlogo_bits` is marked `__aligned(16)`, which is relevant for framebuffer/LCD DMA friendliness and linker layout.
- Dependencies/integration: includes `<linux/compiler.h>` for `__aligned`; referenced from `m68328.c` and `head.S` when `CONFIG_PILOT` or `CONFIG_INIT_LCD` is enabled.
- Risks/study notes: this is raw generated asset data with no format metadata beyond width/height; any consumer must already know pixel packing and expected stride. Changes here directly affect ROM size and early-boot display contents.
