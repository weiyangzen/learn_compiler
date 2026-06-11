# Research: sources/binutils-gdb/ld/emulparams/elf64_sparc_sol2.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64_sparc_sol2.sh`
Purpose: Solaris 64-bit SPARC wrapper. Key config: sources SPARC base and `solaris2.sh`, sets 64-bit text start, `EXTRA_EM_FILE=solaris2`, Solaris output format, `LIBPATH_SUFFIX=/sparcv9`, `LIBPATH_SKIP_NONNATIVE=yes`, interpreter `/usr/lib/sparcv9/ld.so.1`. Dependencies/integration: Solaris multilib/userland variant. Risks/study: library suffix here is a path component, not just `64`.
