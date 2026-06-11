# Research: sources/binutils-gdb/ld/emulparams/elf_x86_64_sol2.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf_x86_64_sol2.sh`
Purpose: Solaris x86-64 wrapper. Key config: sources x86-64 base and `solaris2.sh`, `EXTRA_EM_FILE="solaris2-x86-64"`, Solaris output format, `LIBPATH_SUFFIX=/amd64`, skip nonnative libpath, interpreter `/usr/lib/amd64/ld.so.1`. Dependencies/integration: Solaris multilib/userland specialization. Risks/study: path suffix is directory-style rather than numeric.
