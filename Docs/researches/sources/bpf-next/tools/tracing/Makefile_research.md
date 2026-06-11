# Research: sources/bpf-next/tools/tracing/Makefile

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/Makefile`
- Purpose: top-level build/install/clean dispatcher for tracing tools.
- Important symbols/config: targets `latency` and `rtla`; `$(call descend,...)` into subdirectories; includes `../scripts/Makefile.include`.
- Dependencies/integration: delegates all real build logic to `tools/tracing/latency` and `tools/tracing/rtla`.
- Risks/study notes: very thin wrapper; behavior depends almost entirely on the shared kernel tools build macros and subdir makefiles.
