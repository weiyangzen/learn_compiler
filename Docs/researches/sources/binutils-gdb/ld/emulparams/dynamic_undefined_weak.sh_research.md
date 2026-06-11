# Research: sources/binutils-gdb/ld/emulparams/dynamic_undefined_weak.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/dynamic_undefined_weak.sh`
Purpose: Adds `-z dynamic-undefined-weak` and `-z nodynamic-undefined-weak` option support. Important symbols: parser/help fragments updating `link_info.dynamic_undefined_weak`. Dependencies/integration: sourced by emulations that expose this ELF policy. Risks/study: pure CLI fragment; defaults live elsewhere.
