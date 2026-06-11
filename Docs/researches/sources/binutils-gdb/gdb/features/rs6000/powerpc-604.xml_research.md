# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-604.xml

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-604.xml`
Source schema for the 604 description; it composes `power-core.xml`, `power-fpu.xml`, and `power-oea.xml`, then adds a `604` feature with nine model-specific registers. Important configuration is the absence of an `<architecture>` tag and the simple `<reg name=... bitsize="32"/>` declarations. Integration-wise this is the authoritative editable input for the generated `.c`; risk is that any change here must preserve register ordering expected by the generated output.
