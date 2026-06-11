# Research: sources/bpf-next/arch/m68k/kernel/setup.c

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/setup.c`
- Thin compile-time dispatcher: includes either `setup_mm.c` or `setup_no.c`, and exports `mach_beep` when enabled.
- Important configuration: `CONFIG_MMU` selects the entire setup implementation body.
- Study note: real behavior lives in the included file; this wrapper defines the MMU vs nommu split point.
