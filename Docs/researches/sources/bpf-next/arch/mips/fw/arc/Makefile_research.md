# Research: sources/bpf-next/arch/mips/fw/arc/Makefile

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/fw/arc/Makefile`
Purpose: selects ARC firmware support objects based on config. Key configuration: `cmdline.o` is always built, `env.o/file.o/identify.o/init.o/misc.o` are skipped under `CONFIG_ARC_CMDLINE_ONLY`, and `memory.o`, `arc_con.o`, `promlib.o` are separately gated. Integration: describes the ARC prom library surface.
