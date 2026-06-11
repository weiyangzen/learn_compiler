# Research: sources/binutils-gdb/ld/emulparams/aarch64linux32b.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64linux32b.sh`
Purpose: Big-endian Linux ILP32 wrapper. Key config: sources `aarch64linux32.sh`, sets big-endian output format and BE ILP32 interpreter path. Dependencies/integration: thin big-endian override layer. Risks/study: interpreter path is explicitly BE-specific here, unlike some wrappers that only change format.
