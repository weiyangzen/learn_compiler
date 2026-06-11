# Research: sources/binutils-gdb/gdb/features/microblaze.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/microblaze.xml`
Minimal top-level XML target for generic MicroBlaze, only including `microblaze-core.xml`. It exists so XML-driven and generated-C target descriptions share a single feature source. Risk is limited: any semantic differences between generic and Linux MicroBlaze must come from other layers, not this file.
