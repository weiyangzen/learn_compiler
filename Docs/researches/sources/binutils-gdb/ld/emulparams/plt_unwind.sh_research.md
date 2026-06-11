# Research: sources/binutils-gdb/ld/emulparams/plt_unwind.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/plt_unwind.sh`
Purpose: Adds long options for ld-generated unwind info around PLT stubs. Important symbols: `PLT_UNWIND=yes`, `PARSE_AND_LIST_LONGOPTS`, and parser cases toggling `link_info.no_ld_generated_unwind_info`. Dependencies/integration: sourced by emulations that support synthetic unwind info. Risks/study: flips a negative flag (`no_ld_generated_unwind_info`), so semantic polarity is easy to misread.
