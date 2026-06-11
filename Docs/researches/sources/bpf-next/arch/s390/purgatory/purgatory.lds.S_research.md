# Research: sources/bpf-next/arch/s390/purgatory/purgatory.lds.S

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/purgatory/purgatory.lds.S`
Custom linker script for the freestanding purgatory image. It fixes the image base at zero, lays out `.head.text`, `.text`, `.rodata`, `.data`, `.bss`, defines `_head`/`_text`/`_end` markers, and discards unwind/export sections; dependency is the generic vmlinux linker macros. Integration role is guaranteeing a minimal predictable layout for relocation/self-copy logic; study note: the script keeps `.bss` aligned for easy zeroing.
