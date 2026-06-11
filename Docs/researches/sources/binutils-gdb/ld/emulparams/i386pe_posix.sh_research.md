# Research: sources/binutils-gdb/ld/emulparams/i386pe_posix.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/i386pe_posix.sh`
Purpose: PE i386 POSIX-subsystem variant. Key config: same PE setup as `i386pe.sh` but `SUBSYSTEM=7` and `EXECUTABLE_NAME=a.out`. Dependencies/integration: Cygwin-like/posix-on-PE style target. Risks/study: subsystem value is the distinguishing ABI piece.
