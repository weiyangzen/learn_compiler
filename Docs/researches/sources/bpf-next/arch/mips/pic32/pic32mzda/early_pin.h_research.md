# Research: sources/bpf-next/arch/mips/pic32/pic32mzda/early_pin.h

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pic32/pic32mzda/early_pin.h`
Purpose: declarations and constant tables for early PPS routing. Key contents: enums for input/output functions, macros for encoded input pins, output pin enum, and output function values; declares `pic32_pps_input/output()`. Integration role: compile-time source of raw PPS encodings for `early_pin.c` and `early_console.c`. Risks/study notes: many output function macros reuse the same numeric values under different names because PPS meaning depends on pin group; callers must choose symbols carefully.
