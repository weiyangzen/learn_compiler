# Research: sources/bpf-next/arch/m68k/include/asm/apollohw.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/apollohw.h`
- Apollo platform hardware map: serial controller (`SCN2681`) layout with interleaved dummy bytes, RTC structure, model/physical-address globals, fixed IO base mappings, ISA-to-memory translation, and a platform IRQ base.
- Integration is platform bring-up and legacy driver access to Apollo peripherals. Study note: several definitions rely on external initialization of `*_physaddr` globals, so the header describes access form, not final board addresses.
