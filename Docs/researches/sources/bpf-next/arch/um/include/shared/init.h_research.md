# Research: sources/bpf-next/arch/um/include/shared/init.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/init.h`
- Purpose: UML-specific init/setup/help/exitcall macro framework.
- Important symbols: `__uml_setup`, `__uml_help`, `__uml_postsetup`, `__uml_exitcall`, section attributes, and `struct uml_param`.
- Dependencies/integration: paired with linker sections in `common.lds.S`; used across drivers/kernel code for command-line parsing and teardown.
- Risks/study notes: on `MODULE` builds some macros collapse differently; section placement is the critical ABI.
