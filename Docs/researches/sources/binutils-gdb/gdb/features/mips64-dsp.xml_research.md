# Research: sources/binutils-gdb/gdb/features/mips64-dsp.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/mips64-dsp.xml`
64-bit MIPS DSP extension schema: widened accumulator registers with a still-32-bit `dspctl`. Its role is optional accelerator state for MIPS64 targets. Risk is that mixed widths may be easy to normalize incorrectly in debugger frontends or remote stubs.
