# Research: sources/binutils-gdb/ld/emulparams/aarch64pe.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64pe.sh`
Purpose: PE/COFF linker parameters for AArch64 Windows targets. Key config: `SCRIPT_NAME=pep`, `OUTPUT_FORMAT="pei-aarch64-little"`, relocatable format `pe-aarch64-little`, PE subsystem default, underscore initial symbol char, page size, auto-import generation. Dependencies/integration: drives PE template/emulation instead of ELF. Risks/study: this is a format-family switch, not a minor variant; PE semantics come from `TEMPLATE_NAME=pep`.
