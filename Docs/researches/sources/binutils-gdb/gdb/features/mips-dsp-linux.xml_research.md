# Research: sources/binutils-gdb/gdb/features/mips-dsp-linux.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips-dsp-linux.xml`
Top-level Linux MIPS target description composing CPU, CP0, FPU, DSP, and a Linux-only `restart` system register. It is the declarative source for the generated C initializer. Risk is that feature order determines implicit numbering for later included registers, so reordering includes would break ABI compatibility.
