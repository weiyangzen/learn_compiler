# Research: sources/binutils-gdb/ld/emulparams/tic54xcoff.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/tic54xcoff.sh`
Purpose: TI C54x COFF configuration. Key config: output `coff1-c54x`, `ENTRY=_c_int00`, text start `0x0080`, page size `0x1000`, `TEMPLATE_NAME=ticoff`, `OUTPUT_FORMAT_TEMPLATE=tic54x`. Dependencies/integration: TI DSP COFF target. Risks/study: entry symbol is DSP-runtime specific.
