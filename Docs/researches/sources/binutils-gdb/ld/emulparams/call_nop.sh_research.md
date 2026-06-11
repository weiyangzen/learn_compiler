# Research: sources/binutils-gdb/ld/emulparams/call_nop.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/call_nop.sh`
Purpose: Injects x86 `-z call-nop=*` option help and parsing into generated emulation code. Important symbols: `PARSE_AND_LIST_OPTIONS_CALL_NOP`, `PARSE_AND_LIST_ARGS_CASE_Z_CALL_NOP`, default `CALL_NOP_BYTE=0x67`, and mutations of `params.call_nop_as_suffix`/`params.call_nop_byte`. Dependencies/integration: concatenated into emulation C fragments by `genscripts.sh`/templates. Risks/study: parsing accepts named and numeric prefix/suffix forms; malformed numbers are fatal.
