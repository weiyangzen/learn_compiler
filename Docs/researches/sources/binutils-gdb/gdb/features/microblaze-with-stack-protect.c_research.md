# Research: sources/binutils-gdb/gdb/features/microblaze-with-stack-protect.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/microblaze-with-stack-protect.c`
Generated composite target description with base MicroBlaze core plus stack-protect feature. The critical integration detail is numbering continuity: stack-protect registers are emitted as `57` and `58` after the 57 core registers. Study note: unlike `microblaze-linux.c`, this file does not set architecture or OS ABI, so it is a plain feature composition rather than an OS-specific top-level description.
