# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-750.xml

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-750.xml`
Editable source for 750/740; it composes core/FPU/OEA and adds a `750` feature block with explicit `regnum="124"` on `ummcr0`, after which numbering resumes implicitly. That explicit hole is the most important configuration in the file. Study note: this XML shows how generator input preserves historical/non-contiguous regmaps.
