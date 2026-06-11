# Research: sources/bpf-next/arch/um/include/asm/common.lds.S

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/common.lds.S`
- Purpose: shared linker-script fragment for UML sections.
- Important symbols: section layout for `.uml.setup.init`, `.uml.help.init`, `.uml.postsetup.init`, initcalls, exitcalls, altinstructions, arrays, and initramfs.
- Dependencies/integration: included from final linker scripts like `dyn.lds.S`; directly supports UML setup/help/exit macros from `shared/init.h`.
- Risks/study notes: section symbol names here are the ABI for setup/help/exitcall iteration code.
