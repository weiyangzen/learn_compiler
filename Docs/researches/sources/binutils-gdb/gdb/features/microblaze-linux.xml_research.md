# Research: sources/binutils-gdb/gdb/features/microblaze-linux.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/microblaze-linux.xml`
Top-level target description for Linux on MicroBlaze, specifying `<architecture>microblaze</architecture>`, `<osabi>GNU/Linux</osabi>`, and including `microblaze-core.xml`. Its role is composition rather than new register definition. Study note: because it only includes the core feature, Linux-specific state is represented via OS ABI tag, not extra registers.
