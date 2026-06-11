# Research: sources/binutils-gdb/gdb/features/microblaze-with-stack-protect.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/microblaze-with-stack-protect.xml`
Composite XML target that includes `microblaze-core.xml` and `microblaze-stack-protect.xml`. Its purpose is to advertise an alternate MicroBlaze register file variant with extra protection registers. Main risk is assuming it implies Linux or another OS; the file is architecture-only.
