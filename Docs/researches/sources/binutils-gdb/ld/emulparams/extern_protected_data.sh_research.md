# Research: sources/binutils-gdb/ld/emulparams/extern_protected_data.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/extern_protected_data.sh`
Purpose: Adds x86 `-z noextern-protected-data`, `-z indirect-extern-access`, and `-z noindirect-extern-access`. Important symbols: parser/help fragments update `link_info.extern_protected_data` and `link_info.indirect_extern_access`. Dependencies/integration: sourced by x86-family emulations. Risks/study: `indirect_extern_access` uses value `2` to encode explicit CLI selection.
