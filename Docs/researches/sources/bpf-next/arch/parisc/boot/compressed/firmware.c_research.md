# Research: sources/bpf-next/arch/parisc/boot/compressed/firmware.c

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/boot/compressed/firmware.c`
Thin wrapper that pulls `../../kernel/firmware.c` into the compressed bootloader build. Integration is purely reuse; substantive behavior is in the included file, so study that source for firmware-width handling and early-console support.
