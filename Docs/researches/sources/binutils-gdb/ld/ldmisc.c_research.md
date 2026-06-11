# Research: sources/binutils-gdb/ld/ldmisc.c

Source group: `group-000496-d8107d8f61b5`
Grouped report: `Docs/researches/groups/group-000496-d8107d8f61b5_research.md`

## `sources/binutils-gdb/ld/ldmisc.c`
- Purpose: diagnostics and misc utilities. It implements the linker’s custom printf-like formatter, warning/error/fatal reporting, map-output helpers, unknown-option warning queueing, abort/assert handling, and percent-decoding utility.
- Important symbols: `vfinfo()` interprets linker-specific format codes (`%C`, `%D`, `%H`, `%pB`, `%pT`, `%X`, `%E`, etc.); `einfo`, `info_msg`, `fatal`, `minfo`, `lfinfo` are the main reporting entrypoints. `percent_decode()` decodes `%xx` and custom `%[name]` tokens.
- Dependencies: BFD for symbol/line lookups and demangling context, lexer globals for script-source diagnostics, `ldmain` globals for `program_name`, `demangling`, `link_info`, `config`.
- Integration role: nearly every module routes user-visible diagnostics through here. Map output and archive/member provenance formatting also live here.
- Notable behavior: `%X` marks link failure by setting `config.make_executable = false`; warnings can be globally suppressed or promoted to fatal by config; `%C`/`%H` cache last function context to reduce repeated “in function” prefixes.
- Risks/study notes: `vfinfo()` manually pre-scans varargs types into a fixed 9-slot array, so format/argument mismatches are dangerous. The formatter mixes BFD lookups, demangling, and script source metadata, making it a key place to understand linker diagnostics.
