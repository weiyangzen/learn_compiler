# Research: sources/binutils-gdb/gdb/features/sparc/sparc64-cp0.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/sparc/sparc64-cp0.xml`
SPARC64 control/system register fragment. It defines `pc`, `npc`, `state`, `fsr`, `fprs`, and `y` at regnums 80-85 with 64-bit widths. Integration role is the control block for SPARC v9 target descriptions. Risk is that SPARC64 moves CP0 numbering higher because the FPU block includes both single and double aliases.
