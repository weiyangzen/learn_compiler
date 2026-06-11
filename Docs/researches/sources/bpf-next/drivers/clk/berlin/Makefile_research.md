# Research: sources/bpf-next/drivers/clk/berlin/Makefile

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/berlin/Makefile`
- Purpose: build manifest for Marvell Berlin clock drivers.
- Important symbols/configuration: always builds `berlin2-avpll.o`, `berlin2-pll.o`, `berlin2-div.o`; conditionally builds `bg2.o` for `CONFIG_MACH_BERLIN_BG2` and `CONFIG_MACH_BERLIN_BG2CD`, and `bg2q.o` for `CONFIG_MACH_BERLIN_BG2Q`.
- Dependencies: Kbuild configuration symbols only.
- Integration role: shows layering: common Berlin clock primitives plus SoC registration files.
- Risks: none in code logic; the main study value is understanding object composition.
- Study notes: read this first to see file grouping before diving into Berlin implementations.
