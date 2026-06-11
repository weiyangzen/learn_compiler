# Research: sources/bpf-next/arch/m68k/68000/screen.h

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/68000/screen.h`
- Purpose: embeds a 320x240 LCD framebuffer image used during board LCD initialization.
- Important symbols: `screen_width`, `screen_height`, and `static unsigned char screen_bits[]`; content is compiled only under `CONFIG_INIT_LCD`.
- Dependencies/integration: included by `dragen2.c`, which points `LSSA` at `screen_bits` for LCD startup.
- Risks/study notes: `static` gives each includer its own copy; that is acceptable only because the header appears intended for single inclusion in one C TU. Asset size is large and directly increases object size.
