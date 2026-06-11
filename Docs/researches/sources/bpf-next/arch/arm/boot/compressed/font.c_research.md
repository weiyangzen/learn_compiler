# Research: sources/bpf-next/arch/arm/boot/compressed/font.c

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/font.c`
- Purpose: embeds the Acorn 8x8 font used by old Acorn decompressor text output paths.
- Important symbols/config: `#include "../../../../lib/fonts/font_acorn_8x8.c"`.
- Dependencies/integration: only linked when `CONFIG_ARCH_ACORN` pulls in `font.o` and `ll_char_wr.o`.
- Risks/study notes: data wrapper only; relevant to legacy framebuffer-ish decompressor output.
