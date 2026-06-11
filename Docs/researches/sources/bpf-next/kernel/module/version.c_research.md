# Research: sources/bpf-next/kernel/module/version.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/version.c`
- Purpose: module symbol/version compatibility checks and helpers for legacy vs extended modversion formats.
- Important symbols: `check_version()`, `check_modstruct_version()`, `same_magic()`, `modversion_ext_start()`, `modversion_ext_advance()`, exported `module_layout()`.
- Behavior: validates imported symbol CRCs against either `__versions` or extended name/CRC sections; `module_layout` is an exported anchor whose signature changes when core module-related structure layouts change.
- Dependencies/integration: used from `main.c` during early checks and symbol resolution; behavior is gated by `CONFIG_MODVERSIONS`.
- Risks/study notes: if version data is absent, forced-load policy may allow progress and taint instead of hard failure. Extended-version section pairing and iteration are easy to overlook.
