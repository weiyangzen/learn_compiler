# Research: sources/binutils-gdb/ld/emulparams/elf32ppcvxworks.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32ppcvxworks.sh`
Purpose: VxWorks PPC32 configuration. Key config: sources common PPC and `plt_unwind`, sets `EXTRA_EM_FILE=ppc32elf`, output format `elf32-powerpc-vxworks`, then sources `vxworks.sh`. Dependencies/integration: VxWorks variant omits the full PPC32 PLT magic file and uses common PPC base. Risks/study: differing source base from `elf32ppc.sh` means PLT section setup is not identical.
