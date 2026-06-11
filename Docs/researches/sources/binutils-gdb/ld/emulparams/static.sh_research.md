# Research: sources/binutils-gdb/ld/emulparams/static.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/static.sh`
Purpose: Injects parsing around dynamic-linker and `-static` handling. Important symbols: extends `PARSE_AND_LIST_ARGS_CASES`; marks `params.has_dynamic_linker` and `params.static_before_all_inputs`. Dependencies/integration: sourced by some x86 emulations to preserve CLI ordering semantics. Risks/study: logic depends on `lang_has_input_file` state external to this fragment.
