# Research: sources/binutils-gdb/ld/emulparams/tic3xcoff.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/tic3xcoff.sh`
Purpose: TI C3x COFF configuration using TIC4x template family. Key config: `SCRIPT_NAME=tic4xcoff`, `OUTPUT_FORMAT="coff2-tic4x"`, `OUTPUT_ARCH="tic3x"`, `TEMPLATE_NAME=ticoff`, `OUTPUT_FORMAT_TEMPLATE=tic4x`. Dependencies/integration: cross-family template reuse. Risks/study: naming mismatch is intentional and non-obvious.
