# Research: sources/binutils-gdb/gdb/features/rs6000/power-vsx.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-vsx.xml`
Defines the upper 64-bit halves `vs0h`-`vs31h` of VSX registers that do not overlap existing FPR/VMX storage. It integrates with FPU and AltiVec features to reconstruct full VSX state. Risk is exactly that partial nature: these registers are only half of the VSX story.
