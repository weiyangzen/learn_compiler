# Research: sources/binutils-gdb/gdb/features/mips-dsp-linux.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips-dsp-linux.c`
Generated Linux/MIPS target description with CPU, CP0, FPU, DSP, and Linux restart register. Key symbols are `initialize_tdesc_mips_dsp_linux`, architecture/OSABI setup, and fixed regnums through `restart` at `79`. Study note: DSP registers are appended after FPU state, so extension presence materially changes later regnums; any mixed-feature consumer must select the matching description exactly.
