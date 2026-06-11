# Research: sources/elfutils/tests/run-debuginfod-section.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-debuginfod-section.sh`
- Purpose/integration: validates debuginfod section download support for both directly indexed files (`-F`) and RPM content (`-R`). Key symbols are `RPM_BUILDID`, `BUILDID`, `DEBUGINFOD_CACHE_PATH`, and server config `-t0 -g0`; it verifies `.debug_info` and `.text` downloads against `objcopy`-extracted originals and later checks client-side section extraction from already cached executable/debuginfo files.
- Risks/study notes: depends on unavailable helpers from `debuginfod-subr.sh` plus `strip`, `readelf`, `objcopy`, `cmp`, `diff`, and `arch`. Exact content validation for RPM-backed files is gated to `x86_64`, so cross-arch coverage is weaker.
