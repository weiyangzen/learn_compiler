# Research: sources/binutils-gdb/ld/emulparams/arm64pe.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/arm64pe.sh`
Purpose: Compatibility alias so Clang’s `arm64pe` name maps to GNU ld’s `aarch64pe` setup. Key config: sources `aarch64pe.sh` directly. Dependencies/integration: naming shim only. Risks/study: good example that emulation names can be compatibility surface, not architecture semantics.
